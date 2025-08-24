Perfect 🚀 let’s wire **your `Depn` struct → MinIO tags** automatically when uploading.

---

### 🔹 Updated `Depn` Struct

```go
type Depn struct {
    Name    string                `form:"name"`
    Depfile *multipart.FileHeader `form:"depfile"`
    Hash    string                `gorm:"-"`
}
```

---

### 🔹 Upload Dependency With Tags

We’ll use the `Name` and `Hash` fields as **object tags**:

```go
func uploadDepToMinio(dep *Depn, bucket string) (url string, err error) {
    if dep.Depfile == nil {
        return "", fmt.Errorf("depfile missing for %s", dep.Name)
    }

    f, err := dep.Depfile.Open()
    if err != nil {
        return "", err
    }
    defer f.Close()

    // Compute hash while uploading
    hasher := sha256.New()
    tee := io.TeeReader(f, hasher)

    objectName := fmt.Sprintf("deps/%s/%s", dep.Name, dep.Depfile.Filename)

    // ✅ Build tags dynamically from struct
    tags := map[string]string{
        "name": dep.Name,
    }

    _, err = minioClient.PutObject(context.Background(), bucket, objectName, tee, dep.Depfile.Size, minio.PutObjectOptions{
        ContentType: "application/octet-stream",
        UserTags:    tags,
    })
    if err != nil {
        return "", err
    }

    dep.Hash = hex.EncodeToString(hasher.Sum(nil))

    // ✅ Add hash as tag separately (needs SetObjectTagging)
    err = minioClient.SetObjectTagging(context.Background(), bucket, objectName, url.Values{
        "hash": []string{dep.Hash},
    })
    if err != nil {
        return "", err
    }

    return fmt.Sprintf("/%s/%s", bucket, objectName), nil
}
```

---

### 🔹 Upload All Dependencies (Async)

```go
func uploadAllDeps(deps []Depn, bucket string) []Depn {
    var wg sync.WaitGroup
    wg.Add(len(deps))

    for i := range deps {
        go func(d *Depn) {
            defer wg.Done()
            if url, err := uploadDepToMinio(d, bucket); err == nil {
                fmt.Println("Uploaded:", url, "Hash:", d.Hash)
            } else {
                fmt.Println("Error uploading", d.Name, ":", err)
            }
        }(&deps[i])
    }

    wg.Wait()
    return deps
}
```

---

### ✅ Example Usage in Fiber Handler

```go
func uploadAddon(c *fiber.Ctx) error {
    form, err := c.MultipartForm()
    if err != nil {
        return err
    }

    var deps []Depn
    depNames := form.Value["dependencies.name"]
    depFiles := form.File["dependencies.depfile"]

    for i := range depNames {
        dep := Depn{Name: depNames[i]}
        if i < len(depFiles) {
            dep.Depfile = depFiles[i]
        }
        deps = append(deps, dep)
    }

    // 🚀 Upload all deps to MinIO with tags
    deps = uploadAllDeps(deps, "addons")

    return c.JSON(deps)
}
```

---

### 🔹 Result in MinIO

Each uploaded object has **tags** like:

```text
name = dep1
hash = b2c39e4a3d...
```

---

👉 Do you want me to also add **app-level tags** (like `AppID`, `WorkAt`) so both `Addon` and its `Dependencies` have contextual metadata inside MinIO?


Yes ✅ MinIO supports **versioning** just like AWS S3 — but it’s different from *object tags*.

There are **two ways** to handle *version* in MinIO:

---

## 🔹 1. Enable MinIO **Object Versioning** (built-in)

If versioning is enabled on a bucket, every time you upload the same object (same key), MinIO will keep the old one and assign a `VersionID`.

### Enable versioning (once per bucket)

```bash
mc alias set local http://127.0.0.1:9000 minioadmin minioadmin
mc version enable local/addons
```

### Upload with Go SDK

```go
info, err := minioClient.PutObject(context.Background(), "addons", "deps/dep1/file.dll", file, size, minio.PutObjectOptions{})
if err != nil {
    log.Fatal(err)
}

fmt.Println("Uploaded version:", info.VersionID)
```

Now MinIO will **keep multiple versions** of the same object.
You can fetch or delete by `VersionID`.

---

## 🔹 2. Add a **custom version tag** (application-managed)

If you want to control version numbers yourself (like `v1.0.0`, `v2.0.1`), just add it as a tag when uploading:

```go
tags := map[string]string{
    "name":    dep.Name,
    "hash":    dep.Hash,
    "version": "1.0.0", // ✅ custom version tag
}

_, err = minioClient.PutObject(context.Background(), "addons", objectName, reader, size, minio.PutObjectOptions{
    ContentType: "application/octet-stream",
    UserTags:    tags,
})
```

Later you can check tags:

```go
res, _ := minioClient.GetObjectTagging(context.Background(), "addons", objectName, minio.GetObjectTaggingOptions{})
fmt.Println("Version:", res.ToMap()["version"])
```

---

## 🔹 3. Hybrid: Use both

* Enable **bucket versioning** → MinIO keeps history.
* Add **app version tag** → your system tracks software version (e.g., dep version, app build version).

---

👉 Do you want me to show you how to **auto-increment version numbers** (e.g., `v1`, `v2`, `v3`) whenever you upload a new file for the same dependency?


Perfect 👍 let’s make MinIO **auto-increment versions** per dependency whenever you upload.
We’ll combine **MinIO tags** + a simple **lookup step**.

---

## 🔹 Strategy

1. When uploading a new file:

   * List existing objects for that dependency.
   * Find the highest `version` tag.
   * Increment it (`v1 → v2`).
2. Upload the file with the new `version` tag.
3. Store `hash` and `name` as before.

---

## 🔹 Go Code Example

```go
func getNextVersion(bucket, objectPrefix string) (string, error) {
    ctx := context.Background()
    objs := minioClient.ListObjects(ctx, bucket, minio.ListObjectsOptions{
        Prefix:    objectPrefix,
        Recursive: true,
    })

    maxVer := 0
    for obj := range objs {
        if obj.Err != nil {
            continue
        }
        // Fetch tags for each object
        tags, err := minioClient.GetObjectTagging(ctx, bucket, obj.Key, minio.GetObjectTaggingOptions{})
        if err != nil {
            continue
        }
        if vStr, ok := tags.ToMap()["version"]; ok {
            var v int
            fmt.Sscanf(vStr, "v%d", &v)
            if v > maxVer {
                maxVer = v
            }
        }
    }

    return fmt.Sprintf("v%d", maxVer+1), nil
}

func uploadDepWithVersion(dep *Depn, bucket string) (string, error) {
    if dep.Depfile == nil {
        return "", fmt.Errorf("depfile missing")
    }

    f, err := dep.Depfile.Open()
    if err != nil {
        return "", err
    }
    defer f.Close()

    hasher := sha256.New()
    tee := io.TeeReader(f, hasher)

    objectPrefix := fmt.Sprintf("deps/%s/", dep.Name)
    objectName := objectPrefix + dep.Depfile.Filename

    // 🔹 Get next version
    version, err := getNextVersion(bucket, objectPrefix)
    if err != nil {
        return "", err
    }

    dep.Hash = hex.EncodeToString(hasher.Sum(nil))

    // 🔹 Upload with tags
    _, err = minioClient.PutObject(context.Background(), bucket, objectName, tee, dep.Depfile.Size, minio.PutObjectOptions{
        ContentType: "application/octet-stream",
        UserTags: map[string]string{
            "name":    dep.Name,
            "hash":    dep.Hash,
            "version": version,
        },
    })
    if err != nil {
        return "", err
    }

    return fmt.Sprintf("/%s/%s (version: %s)", bucket, objectName, version), nil
}
```

---

## 🔹 Example Usage in Fiber

```go
func uploadAddon(c *fiber.Ctx) error {
    depFile, err := c.FormFile("depfile")
    if err != nil {
        return err
    }

    dep := Depn{
        Name:    c.FormValue("name"),
        Depfile: depFile,
    }

    url, err := uploadDepWithVersion(&dep, "addons")
    if err != nil {
        return err
    }

    return c.JSON(fiber.Map{
        "name":    dep.Name,
        "hash":    dep.Hash,
        "version": url,
    })
}
```

---

## 🔹 Result

If you upload the same dependency multiple times:

* 1st upload → version = `v1`
* 2nd upload → version = `v2`
* 3rd upload → version = `v3`

All stored in MinIO with **tags**:

```txt
name = dep1
hash = abcd1234...
version = v3
```

---

👉 Do you want me to make it **per-file versioning** (e.g. `file.dll → v1, file.dll → v2`),
or **per-dependency versioning** (all files under `dep1` share version counter)?

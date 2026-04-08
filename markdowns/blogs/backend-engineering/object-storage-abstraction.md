---
title: "Building an Internal Abstraction Over Object Storage"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 13
---

# Building an Internal Abstraction Over Object Storage

## Learning Objectives
- Explain why coupling application code directly to one cloud storage provider's SDK creates lock-in and testing pain
- Design a small internal interface that lets local development, tests, and production each use a different storage backend transparently
- Implement the interface against both an S3-compatible local server and a cloud object storage provider

## Why This Matters
Nearly every application eventually stores files that don't belong in the primary database — photos, PDFs, exports, backups. Object storage services (S3, Google Cloud Storage, Azure Blob Storage, and self-hosted S3-compatible servers) are the standard tool for this, but their SDKs differ in shape, and calling one of them directly from business logic scattered across the codebase means: local development either needs real cloud credentials or can't run at all, tests need to mock a vendor SDK instead of a small interface you control, and switching providers later means hunting down every call site. A thin internal abstraction — one interface, swappable implementations — avoids all three problems for a very small amount of upfront code.

## The Concept
The pattern is standard dependency inversion: define a small interface expressing only the operations your application actually needs (put a file, get a file, generate a temporary download link, delete a file), then write one implementation per backend. Because most cloud object storage providers, and self-hosted alternatives like MinIO, expose an S3-compatible API, a single S3-client-based implementation can often serve both local development (pointed at a local MinIO instance) and production (pointed at real cloud storage) just by changing the endpoint URL and credentials — configuration, not code.

The interface should be defined in terms of the application's vocabulary (`upload_vehicle_photo`, not `put_object`) only if that adds real clarity; often a generic `upload`/`download`/`generate_download_url` interface is enough, with the business-specific key naming handled by the calling code.

## Code Example
Consider a car rental platform that stores vehicle photos and signed rental contracts. Locally, developers run MinIO in Docker; in production, the same code talks to a cloud storage bucket.

```python
# storage/interface.py
from abc import ABC, abstractmethod
from datetime import timedelta


class ObjectStorage(ABC):
    @abstractmethod
    async def upload(self, key: str, data: bytes, content_type: str) -> None: ...

    @abstractmethod
    async def download(self, key: str) -> bytes: ...

    @abstractmethod
    async def generate_download_url(self, key: str, expires_in: timedelta) -> str: ...

    @abstractmethod
    async def delete(self, key: str) -> None: ...
```

```python
# storage/s3_compatible.py
import boto3
from datetime import timedelta

from .interface import ObjectStorage


class S3CompatibleStorage(ObjectStorage):
    """Works against real AWS S3, or any S3-compatible endpoint (MinIO,
    and most cloud providers' S3-compatibility layer) by changing endpoint_url."""

    def __init__(self, bucket: str, endpoint_url: str | None, access_key: str, secret_key: str):
        self._bucket = bucket
        self._client = boto3.client(
            "s3",
            endpoint_url=endpoint_url,  # None for real AWS; set for MinIO/local
            aws_access_key_id=access_key,
            aws_secret_access_key=secret_key,
        )

    async def upload(self, key: str, data: bytes, content_type: str) -> None:
        self._client.put_object(Bucket=self._bucket, Key=key, Body=data, ContentType=content_type)

    async def download(self, key: str) -> bytes:
        resp = self._client.get_object(Bucket=self._bucket, Key=key)
        return resp["Body"].read()

    async def generate_download_url(self, key: str, expires_in: timedelta) -> str:
        return self._client.generate_presigned_url(
            "get_object",
            Params={"Bucket": self._bucket, "Key": key},
            ExpiresIn=int(expires_in.total_seconds()),
        )

    async def delete(self, key: str) -> None:
        self._client.delete_object(Bucket=self._bucket, Key=key)
```

```python
# storage/factory.py
from settings import get_settings, Environment
from .s3_compatible import S3CompatibleStorage
from .interface import ObjectStorage


def build_storage() -> ObjectStorage:
    settings = get_settings()
    if settings.environment is Environment.LOCAL:
        return S3CompatibleStorage(
            bucket="rental-dev",
            endpoint_url="http://localhost:9000",   # local MinIO container
            access_key=settings.storage_access_key,
            secret_key=settings.storage_secret_key,
        )
    return S3CompatibleStorage(
        bucket=settings.storage_bucket,
        endpoint_url=None,                          # real cloud endpoint
        access_key=settings.storage_access_key,
        secret_key=settings.storage_secret_key,
    )
```

```python
# usage in a request handler
storage: ObjectStorage = build_storage()

async def upload_vehicle_photo(vehicle_id: str, image_bytes: bytes) -> str:
    key = f"vehicles/{vehicle_id}/photo.jpg"
    await storage.upload(key, image_bytes, content_type="image/jpeg")
    return await storage.generate_download_url(key, expires_in=timedelta(hours=1))
```

```yaml
# docker-compose.yml (local development)
services:
  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    ports: ["9000:9000", "9001:9001"]
    environment:
      MINIO_ROOT_USER: devkey
      MINIO_ROOT_PASSWORD: devsecret
```

## Common Pitfalls
- Leaking provider-specific types (a raw SDK response object) through the interface, which defeats the purpose of abstracting the provider away.
- Generating permanent public URLs for content that should be access-controlled, instead of short-lived signed URLs scoped to one file and one expiration.
- Not testing the abstraction against the real local backend (MinIO) at least in integration tests — a mock-only test suite can pass while the real S3-compatible calls are subtly wrong.
- Assuming every cloud provider's S3-compatibility layer supports every S3 API feature identically; some multipart-upload or ACL behaviors differ subtly and are worth verifying before depending on them.
- Baking bucket names or credentials into code instead of settings, making the same abstraction accidentally provider-specific anyway.

## Try It Yourself
Add a second implementation of `ObjectStorage` backed by the local filesystem (writing to a directory instead of any network service), useful for unit tests that shouldn't require Docker or network access at all, and wire `build_storage()` to return it when running under a test settings profile.

## Further Reading
- AWS S3 API documentation, "Amazon S3 REST API" (the de facto standard most S3-compatible services implement)
- MinIO documentation, "S3 Compatibility"
- Martin Fowler, "InversionOfControl" and the broader dependency-inversion principle

## Key Takeaways
- A thin interface over object storage decouples application code from any one provider's SDK.
- Because most providers speak an S3-compatible API, one implementation can often serve local development (via MinIO), tests, and production alike, differing only by configuration.
- Keep the interface in the application's own vocabulary and never leak provider-specific types through it.
- Prefer short-lived signed URLs over permanent public links for anything that isn't meant to be public.

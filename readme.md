# Architecture System Changes - Cache Component Support

## Overview
This document describes the changes implemented to add support for a new **cache** component type to the architecture generation system. The cache component uses Redis as the underlying technology.

## Modified Files

### 1. `arch.tx` (Grammar Definition)
**Purpose:** Defines the DSL (Domain Specific Language) syntax for the architecture model.

#### Changes Made:
- **Added `'cache'` to ComponentType:**
  ```
  ComponentType:
      'frontend' | 'backend' | 'database' | 'cache'
  ;
  ```
  This allows users to define cache components in the architecture model.

- **Added `'cache_connector'` to ConnectorType:**
  ```
  ConnectorType:
      'http' | 'db_connector' | 'cache_connector'
  ;
  ```
  This enables defining connections between components and cache services.

---

### 2. `transformations.py` (Code Generation Logic)
**Purpose:** Contains transformation functions that generate Docker configurations and application code from the architecture model.

#### Changes Made:

##### a) New Function: `generate_cache(name)`
```python
def generate_cache(name):
    path = f'skeleton/{name}'
    os.makedirs(path, exist_ok=True)
    # Redis doesn't need custom config files, will use official image
    # No additional files needed for basic Redis cache
```
- Creates the directory structure for the cache component
- Redis uses the official Docker image, so no custom configuration files are needed
- This is simpler than other components because Redis works out-of-the-box

##### b) Updated Function: `generate_docker_compose(components)`
Added cache handling in the Docker Compose generation:
```python
elif ctype == "cache":
    f.write("    image: redis:7-alpine\n")
    f.write("    ports:\n")
    f.write("      - '6379:6379'\n")
```
- Uses the official `redis:7-alpine` Docker image (lightweight version)
- Exposes port 6379 (Redis default port)
- No build step required since it uses a pre-built image

##### c) Updated Function: `apply_transformations(model)`
Added cache component processing:
```python
elif e.type == 'cache':
    generate_cache(e.name)
```
- Calls `generate_cache()` when a cache component is found in the model
- Integrates cache generation into the transformation pipeline

---

### 3. `model.arch` (Architecture Model)
**Purpose:** Defines the concrete architecture of the application using the DSL.

#### Changes Made:
- **Added cache component definition:**
  ```
  component cache lssa_cache
  ```
  Declares a cache component named `lssa_cache`

- **Added cache connector:**
  ```
  connector cache_connector lssa_be -> lssa_cache
  ```
  Defines the connection from the backend (`lssa_be`) to the cache (`lssa_cache`)

---

## Architecture Overview

### Before (3-tier architecture):
```
Frontend (lssa_fe) 
    ↓ [http]
Backend (lssa_be) 
    ↓ [db_connector]
Database (lssa_db)
```

### After (4-tier architecture with cache):
```
Frontend (lssa_fe) 
    ↓ [http]
Backend (lssa_be) ----→ Cache (lssa_cache)
    ↓ [db_connector]    [cache_connector]
Database (lssa_db)
```

---

## Technology Used

### Redis Cache
- **Image:** `redis:7-alpine`
- **Port:** 6379
- **Type:** In-memory data store
- **Use Cases:** 
  - Session storage
  - Query result caching
  - Rate limiting
  - Real-time analytics

---

## Generated Docker Compose Structure

When the generation script runs, the cache component is added to `docker-compose.yml`:

```yaml
services:
  lssa_cache:
    image: redis:7-alpine
    ports:
      - '6379:6379'
```

---

## How to Use

### 1. Define a cache component in your model:
```
component cache my_cache
```

### 2. Connect it to other components:
```
connector cache_connector my_backend -> my_cache
```

### 3. Run the generation script:
```bash
python generation.py
```

### 4. The system will:
- Create the cache directory structure
- Add the cache service to `docker-compose.yml`
- Use the official Redis Docker image

---

## Files NOT Modified
- `metamodel.py` - No changes needed (uses the grammar from arch.tx)
- `generation.py` - No changes needed (orchestration logic remains the same)
- `Dockerfile` - No changes needed (same dependencies)

---

## Benefits of This Implementation

1. **Extensible Design:** Easy to add more component types following the same pattern
2. **Minimal Configuration:** Redis works out-of-the-box without custom config files
3. **Industry Standard:** Redis is widely used for caching in production systems
4. **Docker-Native:** Uses official Redis image from Docker Hub
5. **Performance:** Alpine-based image is lightweight and efficient

---

## Next Steps (Optional Enhancements)

To fully utilize the cache in your application, you could:

1. **Update Backend Code** to include Redis client:
   - Add `redis` package to requirements
   - Implement caching logic in `app.py`
   - Cache frequently accessed database queries

2. **Add Health Checks:**
   - Monitor Redis availability
   - Implement fallback mechanisms

3. **Configure Persistence:**
   - Add volume mounts for Redis data persistence
   - Configure Redis snapshots (RDB) or append-only file (AOF)

---

## Testing the Changes

1. Run the generation script:
   ```bash
   python generation.py
   ```

2. Start the services:
   ```bash
   cd skeleton
   docker-compose up
   ```

3. Verify Redis is running:
   ```bash
   docker-compose ps
   ```

4. Test Redis connection:
   ```bash
   docker-compose exec lssa_cache redis-cli ping
   # Should return: PONG
   ```

---


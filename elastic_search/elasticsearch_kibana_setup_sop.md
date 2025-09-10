# SOP: Setting up Elasticsearch and Kibana on Mac

## 1. Install Elasticsearch

**Option A (Homebrew 8.x, recommended):**
```bash
brew tap elastic/tap
brew install elastic/tap/elasticsearch-full
```

**Option B (Docker, lightweight):**
```bash
docker run -p 9200:9200 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:8.15.0
```

**Option C (Manual 7.x tarball, with JDK 17):**
- Install JDK 17:
  ```bash
  brew install openjdk@17
  ```
- Set environment variables:
  ```bash
  export ES_JAVA_HOME="$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home"
  export JAVA_HOME="$ES_JAVA_HOME"
  ```
- Run Elasticsearch:
  ```bash
  elasticsearch -E xpack.ml.enabled=false -E discovery.type=single-node -E xpack.security.enabled=false
  ```

---

## 2. Verify Elasticsearch is Running

- Visit [http://localhost:9200](http://localhost:9200)
- You should see cluster info JSON with version number and tagline **"You Know, for Search"**.

---

## 3. Install Kibana

- Using Homebrew:
  ```bash
  brew install elastic/tap/kibana-full
  kibana
  ```
- Open Kibana at [http://localhost:5601](http://localhost:5601)

---

## 4. Create an Index (Dev Tools)

In **Kibana → Dev Tools → Console**, run:
```json
PUT my-books
{
  "mappings": {
    "properties": {
      "title":  { "type": "text" },
      "author": { "type": "keyword" },
      "year":   { "type": "integer" },
      "tags":   { "type": "keyword" }
    }
  }
}
```

---

## 5. Add Documents

```json
POST my-books/_doc/1
{ "title":"Elasticsearch Guide","author":"Wanying","year":2025,"tags":["search","guide"] }

POST my-books/_doc/2
{ "title":"Learning Search","author":"Alice","year":2023,"tags":["search"] }
```

---

## 6. Run Queries

**Match All:**
```json
GET my-books/_search
{ "query": { "match_all": {} } }
```

**Match Text:**
```json
GET my-books/_search
{ "query": { "match": { "title": "search" } } }
```

**Filter by Author:**
```json
GET my-books/_search
{ "query": { "term": { "author": "Alice" } } }
```

**Range Query:**
```json
GET my-books/_search
{ "query": { "range": { "year": { "gte": 2024 } } } }
```

---

## 7. Aggregations Example

```json
GET my-books/_search
{
  "size": 0,
  "aggs": { "by_author": { "terms": { "field": "author" } } }
}
```

---

## 8. Clean Up

- Delete a document:
```bash
DELETE my-books/_doc/2
```

- Delete entire index:
```bash
DELETE my-books
```

# Crawlora Python SDK Recipes

## Authentication

```python
crawlora = CrawloraClient(api_key=os.environ["CRAWLORA_API_KEY"])
```

Self-service account endpoints can use JWT auth:

```python
crawlora = CrawloraClient(jwt_token=os.environ["CRAWLORA_JWT_TOKEN"])
```

## Typed Endpoint Stubs

```python
result = crawlora.bing.search(q="coffee shops", count=10)
result["data"]["results"][0]["title"]
```

## Typed Dynamic Operations

```python
result = crawlora.request("bing-search", {"q": "coffee shops"})
result["data"]["results"][0]["title"]
```

Literal operation ids infer response aliases in type checkers. Use grouped
endpoint methods for ordinary app code and dynamic operation calls when your app
stores operation ids in configuration, queues, or jobs.

## Reddit And Brand

Newer platforms are grouped like every other endpoint:

```python
posts = crawlora.reddit.search(q="python", subreddit="programming")
post_with_metrics = crawlora.reddit.post(id="1v8hy3q", include_metrics=True)
comments_with_metrics = crawlora.reddit.comments(id="1v8hy3q", include_metrics=True, limit=25)
brand = crawlora.brand.retrieve(domain="stripe.com")
```

Omit `include_metrics` for the 1-credit feed mode. Set it to `True` for the
3-credit anonymous HTML mode with public post and comment engagement metrics.

## Formula 1, BoardGameGeek, and Cricbuzz

The 1.51.0 contract adds these public platform groups. The full generated
reference is in [`operations.md`](operations.md).

```python
seasons = crawlora.request("formula1-seasons", {})
taxonomy = crawlora.request("boardgamegeek-taxonomy", {})
navigation = crawlora.request("cricbuzz-navigation", {})
```

## Epic Games, Hearthstone, NHL, and Serebii

The contract now includes free-game promotions, card filters, NHL season discovery,
and Pokémon GO event listings. See [`operations.md`](operations.md) for the full
operation reference.

```python
promotions = crawlora.request("epicgames-free-promotions", {})
filters = crawlora.request("hearthstone-filters", {})
seasons = crawlora.request("nhl-seasons", {})
events = crawlora.request("serebii-pokemongo-events", {"category": "events.shtml"})
```

## NBA and HLTV

Use the new basketball catalog/standings endpoints alongside competitive Counter-Strike rankings.

```python
enums = crawlora.request("nba-enums", {})
standings = crawlora.request("nba-standings", {})
rankings = crawlora.request("hltv-rankings", {})
```

## Company Job Searches

Search public job listings directly from employer career sites:

```python
amazon = crawlora.amazon_jobs.search(q="software engineer", country="US")
apple = crawlora.apple_jobs.search(q="machine learning", location="United States")
google = crawlora.google_jobs.search(q="data scientist", location="Singapore")
meta = crawlora.meta_jobs.search(q="product manager", is_remote_only=True)
tesla = crawlora.tesla_jobs.list(query="manufacturing", location="Texas")
```

## Threads Public Lookups

```python
profile = crawlora.threads.profile(username="zuck")
post = crawlora.threads.post(username="zuck", code="DakyAavlKLZ")
results = crawlora.threads.search(q="openai")
posts = crawlora.threads.profile_posts(username="zuck")
replies = crawlora.threads.post_replies(username="zuck", code="DakyAavlKLZ")
```

## Box Office Mojo Dataset

Search theatrical box-office records, fetch one title, and facet the same filter set.

```python
titles = crawlora.datasets.boxofficemojo_search(q="avatar", sort="worldwide_desc")
avatar = crawlora.datasets.boxofficemojo_item(title_id="tt0499549")
years = crawlora.datasets.boxofficemojo_facets(facet="years_active", gross_band="over_1b")
```

## Software, Reviews, And Market Datasets

Build a Chrome extension competitive-intelligence view without downloading the
whole catalog: create a high-adoption shortlist, load chart-ready market
metrics, watch movers, and audit permission changes or one item's history.

```python
extensions = crawlora.datasets.chrome_extensions_search(q="productivity", min_users=10000, sort="users_desc", page_size=20)
metrics = crawlora.datasets.chrome_extensions_metrics(days=30, limit=10)
movers = crawlora.datasets.chrome_extensions_trending(item_type="extension", page_size=20)
permission_changes = crawlora.datasets.chrome_extensions_changes(change_type="permissions", limit=25)
history = crawlora.datasets.chrome_extensions_history(id="fjgncogppolhfdpijihbpfmeohpaadpc", limit=90)

cities = crawlora.datasets.numbeo_cities_search(country="Portugal", sort="quality_of_life_desc")
software = crawlora.capterra.search(q="project management")
games = crawlora.metacritic.browse(type="game", sort="score")
```

## Airbnb Host Profiles

Look up a public Airbnb host, then page through their listings and guest reviews.

```python
host = crawlora.airbnb.host(id="65056940")
listings = crawlora.airbnb.host_listings(id="65056940", page=1)
reviews = crawlora.airbnb.host_reviews(id="65056940", page=1)
```



## Airbnb Markets Dataset

Aggregate Airbnb short-term-rental market data — listing supply, ratings and nightly-price bands rolled up by country, metro and geo cell. Aggregate-only.

```python
markets = crawlora.datasets.airbnb_markets_search(group_by="country", sort="listings_desc")
fr = crawlora.datasets.airbnb_markets_item(country="FR")
density = crawlora.datasets.airbnb_markets_nearby(lat=48.86, lon=2.35, radius_m=5000)
```

## Airbnb Markets Dataset

Aggregate Airbnb short-term-rental market data — listing supply, ratings and nightly-price bands rolled up by country, metro and geo cell. Aggregate-only.

```python
markets = crawlora.datasets.airbnb_markets_search(group_by="country", sort="listings_desc")
fr = crawlora.datasets.airbnb_markets_item(country="FR")
density = crawlora.datasets.airbnb_markets_nearby(lat=48.86, lon=2.35, radius_m=5000)
```

## TrustMRR Verified Startup Revenues

Browse verified startup revenues and the acquisition marketplace on TrustMRR: the marketplace snapshot, the revenue leaderboard, startup detail, and categories.

```python
deals = client.trust_mrr.trustmrr_marketplace()
board = client.trust_mrr.trustmrr_leaderboard(metric="mrr")
startup = client.trust_mrr.trustmrr_startup(slug="stan")
cats = client.trust_mrr.trustmrr_categories()
saas = client.trust_mrr.trustmrr_category(slug="saas")
```

## Retries, Timeouts, And Headers

```python
crawlora = CrawloraClient(
    api_key=os.environ["CRAWLORA_API_KEY"],
    retries=2,
    retry_delay=0.25,
    headers={"x-client": "example"},
)

result = crawlora.bing.search(q="coffee shops", _timeout=10)
```

Request headers override default auth, user-agent, and content headers
case-insensitively. Retryable API responses honor positive `Retry-After`
headers, capped at 30 seconds.

## Text Responses

`_response_type` must be `auto`, `json`, or `text`.

```python
text = crawlora.youtube.transcript(
    id="VIDEO_ID",
    format="text",
    _response_type="text",
)
```

## Errors

```python
try:
    crawlora.bing.search(q="coffee shops")
except CrawloraError as error:
    print(error.status, error.code, error.raw_body, error.headers)
```

## Custom Retries And Observability

```python
crawlora = CrawloraClient(
    retries=3,
    max_retry_delay=10.0,
    retry_statuses=[429, 503],                          # or:
    retry_predicate=lambda status, error: status >= 500,
    on_retry=lambda attempt, error, delay: print("retry", attempt, error.status),
    request_id=True,                                    # sets x-request-id; available as error.request_id
    logger=lambda event: print(event),
)
```

Branch on `CrawloraClientError` (4xx), `CrawloraServerError` (5xx), and
`CrawloraNetworkError` (transport).

## Async

```python
from crawlora import AsyncCrawloraClient  # pip install crawlora[async] for true async

async with AsyncCrawloraClient(api_key="...") as crawlora:
    result = await crawlora.bing.search(q="coffee")
    async for item in crawlora.paginate_items("ebay-seller-feedback", {"seller": "acme"}):
        ...
```

## Pagination

```python
# page/offset (auto-detected)
for page in crawlora.paginate("ebay-seller-feedback", {"seller": "acme"}):
    ...

# per-item iteration
for item in crawlora.paginate_items("ebay-seller-feedback", {"seller": "acme"}):
    ...

# cursor/token pagination
for page in crawlora.paginate("producthunt-leaderboard", cursor_param="cursor", next_cursor=lambda p: p.get("next_cursor")):
    ...
```

## Streaming Responses

```python
stream = crawlora.request("bing-search", {"q": "coffee"}, response_type="stream")
data = stream.read()  # file-like; AsyncCrawloraClient with httpx streams incrementally
```

## Environment Variables

`CRAWLORA_API_KEY` and `CRAWLORA_BASE_URL` are used when not set explicitly
(precedence: argument > env > default).

## Middleware

```python
crawlora = CrawloraClient(
    before_request=lambda ctx: ctx["headers"].__setitem__("x-signature", sign(ctx)),
    after_response=lambda op, status, headers, body: body,  # return a value to transform
)
```

## Idempotency And Per-Request Retries

```python
crawlora = CrawloraClient(idempotency_keys=True)  # stable key on POST/PATCH retries

crawlora.request("bing-search", {"q": "coffee"}, retries=5, retry_predicate=lambda status, err: status >= 500)
```

## Rate Limiting And Pooling

```python
# <= 10 requests/sec, <= 4 in flight; keep-alive pool by default
with CrawloraClient(rate_limit=10, max_concurrency=4) as crawlora:
    crawlora.bing.search(q="coffee")
```

## Ticketmaster, MLB, And Target

```python
events = crawlora.request("ticketmaster-search-events", {"keyword": "jazz", "page": 1})
schedule = crawlora.request("mlb-schedule", {"date": "2026-08-01"})
filters = crawlora.request("target-filter-options", {"category_id": "5xt1a"})
```

## Optional Live Smoke Tests

```sh
CRAWLORA_API_KEY=... python3 examples/bing_search.py
CRAWLORA_API_KEY=... CRAWLORA_YOUTUBE_VIDEO_ID=... python3 examples/youtube_transcript.py
```

## Etsy

```python
results = crawlora.request("etsy-search", {"q": "handmade mug"})
listing = crawlora.request("etsy-listing", {"id": "4474501681"})
shop = crawlora.request("etsy-shop", {"id": "gaguatelier"})
```

## Twitch And SoundCloud

```python
channel = crawlora.request("twitch-channel", {"login": "caedrel"})
streams = crawlora.request("twitch-streams", {"game": "league-of-legends", "limit": 20})
track = crawlora.request("soundcloud-track", {"url": "https://soundcloud.com/artist/track-name"})
```

## News Publishers And Sports

```python
news = crawlora.al_com.alcom_news()
sports = crawlora.sportskeeda.news()
```

## Recipe Search in v1.53.0

Search AllRecipes through the generated client; the full endpoint contract is in [`operations.md`](operations.md).

```python
recipes = crawlora.request("allrecipes-search", {"q": "vegetarian pasta"})
```

## Racing, Golf, and Tennis in v1.53.0

The current contract includes NASCAR race schedules, PGA Tour player records, MotoGP riders, and WTA player and tournament data. See [`operations.md`](operations.md) for every operation.

```python
tracks = crawlora.request("nascar-tracks", {})
players = crawlora.request("wta-player-search", {"q": "Iga Swiatek"})
```


## Additional Platform Catalogs

Yahoo Flea catalog relation lookup:

```python
related = crawlora.request("yahooflea-catalog-related-catalogs", {"catalog_id": "catalog-id"})
```


```python
arena_club = crawlora.request("arenaclub-auction-wins", {})
refurbished = crawlora.request("backmarket-categories", {"market": "us"})
beckett = crawlora.request("beckett-pop-report-card", {"master_item_id": 12345, "grade_value": "10"})
bunjang = crawlora.request("bunjang-categories", {})
card_trader = crawlora.request("cardtrader-blueprint", {"id": 123, "game": "magic"})
collectr = crawlora.request("collectr-filters", {"kind": "categories"})
dlsite = crawlora.request("dlsite-genres", {"site": "maniax"})
kream = crawlora.request("kream-brand-products", {"slug": "brand-slug"})
vivid_seats = crawlora.request("vividseats-categories", {"category_id": "2"})
auctions = crawlora.request("yahooauctions-categories", {})
flea = crawlora.request("yahooflea-barter-fan-favorites", {"q": "cards"})
yuyutei = crawlora.request("yuyutei-card", {"game": "ws", "set": "set-id", "card_id": "card-id"})
```

```python
crunchbase = crawlora.request("crunchbase-filters", {})
hackernews = crawlora.request("hackernews-maxitem", {})
kworb = crawlora.request("kworb-radio", {})
linkme = crawlora.request("linkme-page", {})
pillar = crawlora.request("pillar-page", {})
stan = crawlora.request("stan-page", {})
steamcharts = crawlora.request("steamcharts-search", {"q": "dota 2"})
taplink = crawlora.request("taplink-page", {})
tcdb = crawlora.request("tcdb-card-of-the-day", {})
```

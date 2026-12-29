# Reference
## Achievements
<details><summary><code>client.achievements.<a href="src/trophy/achievements/client.py">all</a>(...) -> typing.List[AchievementWithStatsResponse]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all achievements and their completion stats.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.achievements.all_(
    user_attributes="plan-type:premium,region:us-east",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_attributes:** `typing.Optional[str]` — Optional colon-delimited user attributes in the format attribute:value,attribute:value. Only achievements accessible to a user with the provided attributes will be returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.achievements.<a href="src/trophy/achievements/client.py">complete</a>(...) -> AchievementCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mark an achievement as completed for a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpsertedUser
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.achievements.complete(
    key="finish-onboarding",
    user=UpsertedUser(
        email="user@example.com",
        tz="Europe/London",
        subscribe_to_emails=True,
        id="user-id",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Unique reference of the achievement as set when created.
    
</dd>
</dl>

<dl>
<dd>

**user:** `UpsertedUser` — The user that completed the achievement.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Rewards
<details><summary><code>client.rewards.<a href="src/trophy/rewards/client.py">redeem</a>(...) -> RedeemRewardResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redeem a reward for a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpsertedUser
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.rewards.redeem(
    key="key",
    user=UpsertedUser(
        id="user-id",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — The key of the reward to redeem.
    
</dd>
</dl>

<dl>
<dd>

**user:** `UpsertedUser` — The user redeeming the reward. The user must already exist.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Metrics
<details><summary><code>client.metrics.<a href="src/trophy/metrics/client.py">event</a>(...) -> EventResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Increment or decrement the value of a metric for a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpsertedUser
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.metrics.event(
    key="words-written",
    idempotency_key="e4296e4b-8493-4bd1-9c30-5a1a9ac4d78f",
    user=UpsertedUser(
        email="user@example.com",
        tz="Europe/London",
        attributes={
            "department": "engineering",
            "role": "developer"
        },
        id="18",
    ),
    value=750,
    attributes={
        "category": "writing",
        "source": "mobile-app"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Unique reference of the metric as set when created.
    
</dd>
</dl>

<dl>
<dd>

**user:** `UpsertedUser` — The user that triggered the event.
    
</dd>
</dl>

<dl>
<dd>

**value:** `float` — The value to add to the user's current total for the given metric.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — The idempotency key for the event.
    
</dd>
</dl>

<dl>
<dd>

**attributes:** `typing.Optional[typing.Dict[str, str]]` — Event attributes as key-value pairs. Keys must match existing event attributes set up in the Trophy dashboard.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.<a href="src/trophy/users/client.py">create</a>(...) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.create(
    id="user-id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpsertedUser` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">get</a>(...) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a single user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.get(
    id="userId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user to get.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">identify</a>(...) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Identify a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.identify(
    id="id",
    email="user@example.com",
    tz="Europe/London",
    sign_up_date="2020-08-20",
    attributes={
        "department": "engineering",
        "role": "developer"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user to identify.
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdatedUser` — The user object.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">update</a>(...) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.update(
    id="id",
    email="user@example.com",
    tz="Europe/London",
    attributes={
        "department": "engineering",
        "role": "developer"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user to update.
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdatedUser` — The user object.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">get_preferences</a>(...) -> UserPreferencesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's notification, streak and agentic messaging preferences.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.get_preferences(
    id="user-123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">update_preferences</a>(...) -> UserPreferencesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a user's notification, streak and agentic messaging preferences. Streak preferences other than `streak.enabled` require streak customization to be enabled in your Trophy dashboard settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, NotificationPreferences
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.update_preferences(
    id="user-123",
    notifications=NotificationPreferences(
        streak_reminder=[
            "email"
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**notifications:** `typing.Optional[NotificationPreferences]` 
    
</dd>
</dl>

<dl>
<dd>

**streak:** `typing.Optional[StreakPreferences]` 
    
</dd>
</dl>

<dl>
<dd>

**messaging:** `typing.Optional[MessagingPreferences]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">all_metrics</a>(...) -> typing.List[MetricResponse]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a single user's progress against all active metrics.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.all_metrics(
    id="userId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">single_metric</a>(...) -> MetricResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's progress against a single active metric.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.single_metric(
    id="userId",
    key="key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — Unique key of the metric.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">metric_event_summary</a>(...) -> typing.List[UsersMetricEventSummaryResponseItem]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a summary of metric events over time for a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.metric_event_summary(
    id="userId",
    key="words-written",
    aggregation="daily",
    start_date="2024-01-01",
    end_date="2024-01-31",
    event_attributes="source:mobile",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — Unique key of the metric.
    
</dd>
</dl>

<dl>
<dd>

**aggregation:** `UsersMetricEventSummaryRequestAggregation` — The time period over which to aggregate the event data.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — The start date for the data range in YYYY-MM-DD format. The startDate must be before the endDate, and the date range must not exceed 400 days.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `str` — The end date for the data range in YYYY-MM-DD format. The endDate must be after the startDate, and the date range must not exceed 400 days.
    
</dd>
</dl>

<dl>
<dd>

**event_attributes:** `typing.Optional[str]` — Optional event attribute key and value to filter the events by, separated by a colon. For example, `source:mobile`. Only one event attribute is supported.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">achievements</a>(...) -> typing.List[UserAchievementWithStatsResponse]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's achievements.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.achievements(
    id="userId",
    include_incomplete="true",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**include_incomplete:** `typing.Optional[typing.Literal]` — When set to 'true', returns both completed and incomplete achievements for the user. When omitted or set to any other value, returns only completed achievements.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">rewards</a>(...) -> typing.List[UserRewardResponse]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get rewards awarded to a user. Filter by redeemed state and the date the reward was awarded.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.rewards(
    id="id",
    redeemed=True,
    start_date="startDate",
    end_date="endDate",
    skip=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the user in your database.
    
</dd>
</dl>

<dl>
<dd>

**redeemed:** `typing.Optional[bool]` — When set, only return rewards that have or have not been redeemed.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — Inclusive start of the awarded-at range, as YYYY-MM-DD in UTC.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Inclusive end of the awarded-at range, as YYYY-MM-DD in UTC.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of rewards to skip. Defaults to 0.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rewards to return. Defaults to 100 and cannot exceed 100.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">goals</a>(...) -> typing.List[GoalResponse]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's goals, each with its steps. Filter by status, and page through them with `skip` and `limit`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.goals(
    id="user-123",
    status="active",
    skip=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[GoalStatus]` — When set, only return goals with this status. A goal's steps come with it, whatever their own status.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of goals to skip. Defaults to 0.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of goals to return. Defaults to 100 and cannot exceed 100.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">create_goal</a>(...) -> GoalResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a goal for a user, or with `parent` a step at the end of that goal's steps.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.create_goal(
    id="user-123",
    key="spanish-exam",
    label="Spanish B1 exam",
    completion="none",
    due_at="2026-11-20T09:00:00Z",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — The goal's key, unique per user. 1–100 letters, numbers, hyphens or underscores, and not `plural` or `singular`.
    
</dd>
</dl>

<dl>
<dd>

**parent:** `typing.Optional[str]` — The key of a goal to add this to as a step, after its last. The parent can't be a step, can't have more than 100 steps, and the request can't have `steps`.
    
</dd>
</dl>

<dl>
<dd>

**label:** `typing.Optional[str]` — What the goal is, as messages name it, e.g. "Spanish B1 exam".
    
</dd>
</dl>

<dl>
<dd>

**completion:** `typing.Optional[GoalCompletion]` — How the goal is completed. Defaults to `manual`.
    
</dd>
</dl>

<dl>
<dd>

**due_at:** `typing.Optional[str]` — When the goal is due, as an ISO 8601 date and time. Without an offset, it's in the user's timezone. Required with `completion: none`.
    
</dd>
</dl>

<dl>
<dd>

**completed_at:** `typing.Optional[str]` — When the user completed the goal, if they already have, as an ISO 8601 date and time. Without an offset, it's in the user's timezone, and a time after now is read as now. Not with `completion: none`, which is never completed, or `completion: metric`, which completes when its metric reaches the target.
    
</dd>
</dl>

<dl>
<dd>

**metric:** `typing.Optional[str]` — The metric's key. Required with `completion: metric`, and only for it.
    
</dd>
</dl>

<dl>
<dd>

**target:** `typing.Optional[float]` — The metric total that completes it. Required with `completion: metric`, and only for it.
    
</dd>
</dl>

<dl>
<dd>

**start:** `typing.Optional[str]` — `completion: metric` only. The date, in the user's timezone, the metric total counts from. Defaults to today.
    
</dd>
</dl>

<dl>
<dd>

**steps:** `typing.Optional[typing.List[GoalStepRequest]]` — The goal's steps, in order, each with its own key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">get_goal</a>(...) -> GoalResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's goal or step by its key, with a goal's steps.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.get_goal(
    id="user-123",
    key="spanish-exam",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — The goal's or step's key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">delete_goal</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a user's goal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.delete_goal(
    id="user-123",
    key="spanish-exam",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — The goal's key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">update_goal</a>(...) -> GoalResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a goal for a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.update_goal(
    id="user-123",
    key="first-essay",
    completed_at="2026-11-12T14:21:08Z",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — The goal's key.
    
</dd>
</dl>

<dl>
<dd>

**label:** `typing.Optional[str]` — What the goal is, as messages name it. Null clears it.
    
</dd>
</dl>

<dl>
<dd>

**completion:** `typing.Optional[GoalCompletion]` — How the goal is completed. Changing it to `none` uncompletes the goal, and needs it to have a `dueAt`; changing it to `metric` needs a `metric` and `target`.
    
</dd>
</dl>

<dl>
<dd>

**due_at:** `typing.Optional[str]` — When the goal is due, as an ISO 8601 date and time. Without an offset, it's in the user's timezone. Null clears it, except with `completion: none`.
    
</dd>
</dl>

<dl>
<dd>

**completed_at:** `typing.Optional[str]` — When the user completed the goal, as an ISO 8601 date and time. Without an offset, it's in the user's timezone, and a time after now is read as now. Null uncompletes it. Not with `completion: none`, which is never completed, or `completion: metric`, which completes when its metric reaches the target.
    
</dd>
</dl>

<dl>
<dd>

**metric:** `typing.Optional[str]` — `completion: metric` only. The metric's key. Changing the metric, target or start checks the goal against its target again, which can complete or uncomplete it; other changes leave a completed goal completed.
    
</dd>
</dl>

<dl>
<dd>

**target:** `typing.Optional[float]` — `completion: metric` only. The metric total that completes it.
    
</dd>
</dl>

<dl>
<dd>

**start:** `typing.Optional[str]` — `completion: metric` only. The date, in the user's timezone, the metric total counts from.
    
</dd>
</dl>

<dl>
<dd>

**steps:** `typing.Optional[typing.List[GoalStepRequest]]` — Replaces the goal's steps, in order: a step whose key the goal has is updated, the others are added, and steps left out are deleted. Not for a step, since steps are one level deep.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">complete_objective</a>(...) -> ObjectiveCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mark an API activation objective as completed for a user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.complete_objective(
    id="user-123",
    key="finish-onboarding",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — The activation objective's key.
    
</dd>
</dl>

<dl>
<dd>

**completed_at:** `typing.Optional[str]` — When the user completed the objective, in ISO 8601.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">streak</a>(...) -> StreakResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's streak data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.streak(
    id="userId",
    history_periods=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**history_periods:** `typing.Optional[int]` — The number of past streak periods to include in the streakHistory field of the  response.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">points</a>(...) -> GetUserPointsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's points for a specific points system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.points(
    id="userId",
    key="points-system-key",
    awards=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**awards:** `typing.Optional[int]` — The number of recent point awards to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">points_boosts</a>(...) -> typing.List[PointsBoost]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get active points boosts for a user in a specific points system. Returns both global boosts the user is eligible for and user-specific boosts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.points_boosts(
    id="userId",
    key="points-system-key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">points_event_summary</a>(...) -> typing.List[UsersPointsEventSummaryResponseItem]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a summary of points awards over time for a user for a specific points system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.points_event_summary(
    id="userId",
    key="points-system-key",
    aggregation="daily",
    start_date="2024-01-01",
    end_date="2024-01-31",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**aggregation:** `UsersPointsEventSummaryRequestAggregation` — The time period over which to aggregate the event data.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — The start date for the data range in YYYY-MM-DD format. The startDate must be before the endDate, and the date range must not exceed 400 days.
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `str` — The end date for the data range in YYYY-MM-DD format. The endDate must be after the startDate, and the date range must not exceed 400 days.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">leaderboard</a>(...) -> UserLeaderboardResponseWithHistory</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's rank, value, and daily ranking history for a specific leaderboard.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.leaderboard(
    id="user-123",
    key="weekly-words",
    run="2025-01-15",
    num_events=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**key:** `str` — Unique key of the leaderboard as set when created.
    
</dd>
</dl>

<dl>
<dd>

**run:** `typing.Optional[str]` — Specific run date in YYYY-MM-DD format. If not provided, returns the user's current run, in their timezone, or the last run once the leaderboard has ended.
    
</dd>
</dl>

<dl>
<dd>

**num_events:** `typing.Optional[int]` — The number of days to return in the leaderboard history for the user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/trophy/users/client.py">wrapped</a>(...) -> WrappedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's year-in-review wrapped data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.wrapped(
    id="user-123",
    year=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**year:** `typing.Optional[int]` — The year to get wrapped data for. Defaults to the current year. Must be an integer between 1 and the current year.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Streaks
<details><summary><code>client.streaks.<a href="src/trophy/streaks/client.py">list</a>(...) -> BulkStreakResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the streak lengths of a list of users, ranked by streak length from longest to shortest.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.streaks.list(
    user_ids=[
        "userIds"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — A list of up to 100 user IDs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Points
<details><summary><code>client.points.<a href="src/trophy/points/client.py">summary</a>(...) -> PointsSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a breakdown of the number of users with points in each range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.points.summary(
    key="points-system-key",
    user_attributes="plan-type:premium,region:us-east",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**user_attributes:** `typing.Optional[str]` — Optional colon-delimited user attribute filters in the format attribute:value,attribute:value. Only users matching ALL specified attributes will be included in the points breakdown.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.points.<a href="src/trophy/points/client.py">system</a>(...) -> PointsSystemResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a points system with its triggers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.points.system(
    key="points-system-key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.points.<a href="src/trophy/points/client.py">boosts</a>(...) -> typing.List[PointsBoost]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all global boosts for a points system. Finished boosts are excluded by default.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.points.boosts(
    key="points-system-key",
    include_finished=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**include_finished:** `typing.Optional[bool]` — When set to 'true', boosts that have finished (past their end date) will be included in the response. By default, finished boosts are excluded.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.points.<a href="src/trophy/points/client.py">levels</a>(...) -> typing.List[PointsLevel]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all levels for a points system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.points.levels(
    key="points-system-key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.points.<a href="src/trophy/points/client.py">level_summary</a>(...) -> PointsLevelSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a breakdown of the number of users at each level in a points system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.points.level_summary(
    key="points-system-key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Key of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Leaderboards
<details><summary><code>client.leaderboards.<a href="src/trophy/leaderboards/client.py">all</a>(...) -> typing.List[LeaderboardsAllResponseItem]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all leaderboards for your organization. Finished leaderboards are excluded by default.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.leaderboards.all_(
    include_finished=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**include_finished:** `typing.Optional[bool]` — When set to 'true', leaderboards with status 'finished' will be included in the response. By default, finished leaderboards are excluded.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.leaderboards.<a href="src/trophy/leaderboards/client.py">get</a>(...) -> LeaderboardResponseWithRankings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a specific leaderboard by its key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.leaderboards.get(
    key="weekly-words",
    offset=1,
    limit=1,
    run="2025-01-15",
    user_id="user-123",
    user_attributes="city:London",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key:** `str` — Unique key of the leaderboard as set when created.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of rankings to skip for pagination.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rankings to return. Cannot be greater than the size of the leaderboard.
    
</dd>
</dl>

<dl>
<dd>

**run:** `typing.Optional[str]` — Specific run date in YYYY-MM-DD format, on or before today in any timezone. If not provided, returns the current run, in the timezone of the user given by userId, or in UTC without one, or the last run once the leaderboard has ended.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — When provided, offset is relative to this user's position on the leaderboard. If the user is not found in the leaderboard, returns empty rankings array.
    
</dd>
</dl>

<dl>
<dd>

**user_attributes:** `typing.Optional[str]` — Attribute key and value to filter the rankings by, separated by a colon. For example, `city:London`. This parameter is required, and only valid for leaderboards with a breakdown attribute.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Attributes
<details><summary><code>client.admin.attributes.<a href="src/trophy/admin/attributes/client.py">list</a>(...) -> ListAttributesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.attributes.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.attributes.<a href="src/trophy/admin/attributes/client.py">create</a>(...) -> CreateAttributesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateAttributeRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.attributes.create(
    request=[
        CreateAttributeRequestItem(
            name="Plan",
            key="plan",
            type="user",
        ),
        CreateAttributeRequestItem(
            name="Device",
            key="device",
            type="event",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateAttributesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.attributes.<a href="src/trophy/admin/attributes/client.py">delete</a>(...) -> DeleteAttributesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete attributes by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.attributes.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000",
        "550e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Attribute IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.attributes.<a href="src/trophy/admin/attributes/client.py">update</a>(...) -> UpdateAttributesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update attributes by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateAttributeRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.attributes.update(
    request=[
        UpdateAttributeRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            name="Subscription Plan",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateAttributesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.attributes.<a href="src/trophy/admin/attributes/client.py">get</a>(...) -> AdminAttribute</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an attribute by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.attributes.get(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the attribute to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Achievements
<details><summary><code>client.admin.achievements.<a href="src/trophy/admin/achievements/client.py">list</a>(...) -> ListAchievementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List achievements.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.achievements.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.achievements.<a href="src/trophy/admin/achievements/client.py">create</a>(...) -> CreateAchievementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create achievements. Trigger-specific fields are required based on `trigger`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateAchievementRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.achievements.create(
    request=[
        CreateAchievementRequestItem(
            name="First Workout",
            trigger="metric",
            metric_id="660f9500-f30c-42e5-b827-557766550001",
            metric_value=1,
        ),
        CreateAchievementRequestItem(
            name="Custom Unlock",
            trigger="api",
            key="custom-unlock",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateAchievementsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.achievements.<a href="src/trophy/admin/achievements/client.py">delete</a>(...) -> DeleteAchievementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete achievements by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.achievements.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000",
        "550e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Achievement IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.achievements.<a href="src/trophy/admin/achievements/client.py">update</a>(...) -> UpdateAchievementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update achievements by ID. Maximum 100 achievements per request. Only provided fields are updated; omitted fields are preserved.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateAchievementRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.achievements.update(
    request=[
        UpdateAchievementRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            name="First Workout Completed",
            status="active",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateAchievementsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.achievements.<a href="src/trophy/admin/achievements/client.py">get</a>(...) -> AdminAchievement</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an achievement by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.achievements.get(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the achievement to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Rewards
<details><summary><code>client.admin.rewards.<a href="src/trophy/admin/rewards/client.py">list</a>(...) -> ListRewardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List rewards.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.<a href="src/trophy/admin/rewards/client.py">create</a>(...) -> CreateRewardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create rewards. Optionally include triggers in each reward payload to create them alongside the reward. A reward with any invalid trigger is not created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateRewardRequestItem, CreateRewardTriggerRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.create(
    request=[
        CreateRewardRequestItem(
            name="Welcome bonus",
            key="welcome-bonus",
            description="Points for finishing onboarding",
            type="points",
            points_system_id="660f9500-f30c-42e5-b827-557766550001",
            points=100,
            max_redemptions=1,
            triggers=[
                CreateRewardTriggerRequestItem(
                    type="achievement",
                    status="active",
                    achievement_id="770a0600-a41d-43f6-c938-668877660002",
                )
            ],
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateRewardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.<a href="src/trophy/admin/rewards/client.py">delete</a>(...) -> DeleteRewardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete rewards by ID. Maximum 100 reward IDs per request. A deleted reward's triggers are deleted too.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Reward IDs to delete. Can be repeated or comma-separated.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.<a href="src/trophy/admin/rewards/client.py">update</a>(...) -> UpdateRewardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update rewards by ID. Maximum 100 rewards per request. Only provided fields are updated; omitted fields are preserved. Use the reward triggers endpoints to change a reward's triggers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateRewardRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.update(
    request=[
        UpdateRewardRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            status="active",
            points=150,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateRewardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.<a href="src/trophy/admin/rewards/client.py">get</a>(...) -> AdminReward</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a reward by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.get(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the reward.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Metrics
<details><summary><code>client.admin.metrics.<a href="src/trophy/admin/metrics/client.py">list</a>(...) -> ListMetricsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List metrics.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.metrics.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.metrics.<a href="src/trophy/admin/metrics/client.py">create</a>(...) -> CreateMetricsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create metrics.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateMetricRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.metrics.create(
    request=[
        CreateMetricRequestItem(
            name="Invites Sent",
            key="invites-sent",
        ),
        CreateMetricRequestItem(
            name="Revenue",
            key="revenue",
            unit_type="currency",
            units="USD",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateMetricsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.metrics.<a href="src/trophy/admin/metrics/client.py">delete</a>(...) -> DeleteMetricsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete metrics by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.metrics.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000",
        "550e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Metric IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.metrics.<a href="src/trophy/admin/metrics/client.py">update</a>(...) -> UpdateMetricsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update metrics by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateMetricRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.metrics.update(
    request=[
        UpdateMetricRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            name="Invites Completed",
            units="invites",
        ),
        UpdateMetricRequestItem(
            id="550e8400-e29b-41d4-a716-446655440001",
            unit_type="number",
            units="dollars",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateMetricsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.metrics.<a href="src/trophy/admin/metrics/client.py">get</a>(...) -> CreatedMetric</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a metric by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.metrics.get(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the metric to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.metrics.<a href="src/trophy/admin/metrics/client.py">batch_events</a>(...) -> BatchEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submit up to 1,000 metric events for asynchronous processing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, BatchMetricEvent, BatchMetricEventUser
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.metrics.batch_events(
    request=[
        BatchMetricEvent(
            key="words-written",
            user=BatchMetricEventUser(
                id="18",
                email="user@example.com",
                tz="Europe/London",
                attributes={
                    "department": "engineering",
                    "role": "developer"
                },
            ),
            value=750,
            attributes={
                "category": "writing",
                "source": "mobile-app"
            },
            idempotency_key="e4296e4b-8493-4bd1-9c30-5a1a9ac4d78f",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.List[BatchMetricEvent]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.metrics.<a href="src/trophy/admin/metrics/client.py">set_baselines</a>(...) -> SetMetricBaselinesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Set historical metric totals for users from before tracking started in Trophy.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, AdminUpsertedUser, MetricBaselineEventAttribute
from trophy.environment import TrophyApiEnvironment
from trophy.admin.metrics import SetMetricBaselinesRequestBaselinesItem

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.metrics.set_baselines(
    baselines=[
        SetMetricBaselinesRequestBaselinesItem(
            user=AdminUpsertedUser(
                id="user-123",
                email="user@example.com",
                tz="Europe/London",
            ),
            metric_id="d01dcbcb-d51e-4c12-b054-dc811dcdc623",
            value=48000,
        ),
        SetMetricBaselinesRequestBaselinesItem(
            user=AdminUpsertedUser(
                id="user-456",
            ),
            metric_id="d01dcbcb-d51e-4c12-b054-dc811dcdc623",
            value=1200,
        ),
        SetMetricBaselinesRequestBaselinesItem(
            user=AdminUpsertedUser(
                id="user-456",
            ),
            metric_id="d01dcbcb-d51e-4c12-b054-dc811dcdc623",
            event_attribute=MetricBaselineEventAttribute(
                attribute_id="4f1c2a9e-7b3d-4e9a-9c51-0d2e5f7b8c34",
                attribute_value="web",
            ),
            value=800,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**baselines:** `typing.List[SetMetricBaselinesRequestBaselinesItem]` — Baselines to set. Maximum 100 per request.
    
</dd>
</dl>

<dl>
<dd>

**notify:** `typing.Optional[bool]` — Send achievement emails, push notifications, and webhooks for any achievements completed. Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Entitlements
<details><summary><code>client.admin.entitlements.<a href="src/trophy/admin/entitlements/client.py">list</a>(...) -> ListEntitlementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List entitlements.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.entitlements.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.entitlements.<a href="src/trophy/admin/entitlements/client.py">create</a>(...) -> CreateEntitlementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create entitlements.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateEntitlementRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.entitlements.create(
    request=[
        CreateEntitlementRequestItem(
            key="unlimited-exports",
            name="Unlimited exports",
            description="Export reports to CSV and PDF without monthly limits.",
        ),
        CreateEntitlementRequestItem(
            key="priority-support",
            name="Priority support",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateEntitlementsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.entitlements.<a href="src/trophy/admin/entitlements/client.py">delete</a>(...) -> DeleteEntitlementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete entitlements by ID. Deleted entitlements are removed from any plans they were attached to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.entitlements.delete(
    ids=[
        "660e8400-e29b-41d4-a716-446655440000",
        "660e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Entitlement IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.entitlements.<a href="src/trophy/admin/entitlements/client.py">update</a>(...) -> UpdateEntitlementsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update entitlements by ID. Fields you leave out don't change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateEntitlementRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.entitlements.update(
    request=[
        UpdateEntitlementRequestItem(
            id="660e8400-e29b-41d4-a716-446655440000",
            name="Unlimited data exports",
            description="Export CSV, PDF, and JSON reports.",
        ),
        UpdateEntitlementRequestItem(
            id="660e8400-e29b-41d4-a716-446655440001",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateEntitlementsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.entitlements.<a href="src/trophy/admin/entitlements/client.py">get</a>(...) -> AdminEntitlement</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an entitlement by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.entitlements.get(
    id="660e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the entitlement to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Features
<details><summary><code>client.admin.features.<a href="src/trophy/admin/features/client.py">list</a>(...) -> ListFeaturesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List features.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.features.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.features.<a href="src/trophy/admin/features/client.py">create</a>(...) -> CreateFeaturesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create features.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateFeatureRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.features.create(
    request=[
        CreateFeatureRequestItem(
            name="Quizzes",
            description="Short quizzes that test what the user has learned.",
            metric_ids=[
                "550e8400-e29b-41d4-a716-446655440000",
                "550e8400-e29b-41d4-a716-446655440001"
            ],
            primary_metric_id="550e8400-e29b-41d4-a716-446655440001",
        ),
        CreateFeatureRequestItem(
            name="Study groups",
            description="Groups where users study together.",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateFeaturesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.features.<a href="src/trophy/admin/features/client.py">delete</a>(...) -> DeleteFeaturesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete features by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.features.delete(
    ids=[
        "880e8400-e29b-41d4-a716-446655440000",
        "880e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Feature IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.features.<a href="src/trophy/admin/features/client.py">update</a>(...) -> UpdateFeaturesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update features by ID. Fields you leave out don't change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateFeatureRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.features.update(
    request=[
        UpdateFeatureRequestItem(
            id="880e8400-e29b-41d4-a716-446655440000",
            description="Five-question quizzes on each topic.",
        ),
        UpdateFeatureRequestItem(
            id="880e8400-e29b-41d4-a716-446655440001",
            name="Study circles",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateFeaturesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.features.<a href="src/trophy/admin/features/client.py">get</a>(...) -> AdminFeature</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a feature by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.features.get(
    id="880e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the feature to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Plans
<details><summary><code>client.admin.plans.<a href="src/trophy/admin/plans/client.py">list</a>(...) -> ListPlansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List plans.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.plans.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.plans.<a href="src/trophy/admin/plans/client.py">create</a>(...) -> CreatePlansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create plans.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreatePlanRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.plans.create(
    request=[
        CreatePlanRequestItem(
            key="pro",
            name="Pro",
            price=10,
            interval="month",
            worth=120,
            entitlement_ids=[
                "660e8400-e29b-41d4-a716-446655440000"
            ],
        ),
        CreatePlanRequestItem(
            key="quarterly",
            name="Quarterly",
            price=25,
            interval="month",
            interval_count=3,
            worth=120,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreatePlansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.plans.<a href="src/trophy/admin/plans/client.py">delete</a>(...) -> DeletePlansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete plans by ID. Subscriptions to a deleted plan stay, with `plan` set to `null`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.plans.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000",
        "550e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Plan IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.plans.<a href="src/trophy/admin/plans/client.py">update</a>(...) -> UpdatePlansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update plans by ID. Fields you leave out don't change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdatePlanRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.plans.update(
    request=[
        UpdatePlanRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            name="Pro (annual)",
            price=100,
            interval="year",
        ),
        UpdatePlanRequestItem(
            id="550e8400-e29b-41d4-a716-446655440001",
            worth=150,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdatePlansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.plans.<a href="src/trophy/admin/plans/client.py">get</a>(...) -> AdminPlan</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a plan by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.plans.get(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the plan to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Subscriptions
<details><summary><code>client.admin.subscriptions.<a href="src/trophy/admin/subscriptions/client.py">list</a>(...) -> ListSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List a user's subscriptions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.subscriptions.list(
    user_id="user-123",
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — The user's ID in your database.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.subscriptions.<a href="src/trophy/admin/subscriptions/client.py">set</a>(...) -> SetSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or replace subscriptions, each matched by `userId` and `key`. Send the whole subscription each time: fields you leave out reset to their defaults.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, SetSubscriptionRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.subscriptions.set(
    request=[
        SetSubscriptionRequestItem(
            user_id="user-123",
            key="sub_1QxYz",
            plan="pro",
            status="trialing",
            product="pro_monthly",
            started_at="2026-09-10T09:00:00Z",
            trial_ends_at="2026-09-17T09:00:00Z",
            period_ends_at="2026-09-17T09:00:00Z",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `SetSubscriptionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.subscriptions.<a href="src/trophy/admin/subscriptions/client.py">delete</a>(...) -> DeleteSubscriptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete subscriptions by ID. Subscriptions from Stripe or RevenueCat are read-only, so each of their IDs is returned as an issue.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.subscriptions.delete(
    ids=[
        "3c2b1a0f-9e8d-4c7b-a6f5-e4d3c2b1a0f9",
        "550e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Subscription IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Points
<details><summary><code>client.admin.points.<a href="src/trophy/admin/points/client.py">set_totals</a>(...) -> SetPointsTotalsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Set users' totals in points systems.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, AdminUpsertedUser
from trophy.environment import TrophyApiEnvironment
from trophy.admin.points import SetPointsTotalsRequestTotalsItem

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.set_totals(
    totals=[
        SetPointsTotalsRequestTotalsItem(
            user=AdminUpsertedUser(
                id="user-123",
                email="user@example.com",
                tz="Europe/London",
            ),
            system_id="0040fe51-6bce-4b44-b0ad-bddc4e123534",
            total=1200,
        ),
        SetPointsTotalsRequestTotalsItem(
            user=AdminUpsertedUser(
                id="user-456",
            ),
            system_id="0040fe51-6bce-4b44-b0ad-bddc4e123534",
            total=300,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**totals:** `typing.List[SetPointsTotalsRequestTotalsItem]` — Totals to set. Maximum 100 per request.
    
</dd>
</dl>

<dl>
<dd>

**notify:** `typing.Optional[bool]` — Send points webhooks for the changes. Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Leaderboards
<details><summary><code>client.admin.leaderboards.<a href="src/trophy/admin/leaderboards/client.py">list</a>(...) -> ListLeaderboardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List leaderboards.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.leaderboards.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.leaderboards.<a href="src/trophy/admin/leaderboards/client.py">create</a>(...) -> CreateLeaderboardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create leaderboards.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateLeaderboardRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.leaderboards.create(
    request=[
        CreateLeaderboardRequestItem(
            name="Revenue Champions",
            key="revenue-champions",
            status="inactive",
            rank_by="metric",
            metric_id="550e8400-e29b-41d4-a716-446655440000",
            max_participants=100,
            start="2026-04-20",
            breakdown_attributes=[
                "550e8400-e29b-41d4-a716-446655440010"
            ],
            run_unit="month",
            run_interval=1,
        ),
        CreateLeaderboardRequestItem(
            name="Streak Legends",
            key="streak-legends",
            status="scheduled",
            rank_by="streak",
            start="2026-04-27",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateLeaderboardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.leaderboards.<a href="src/trophy/admin/leaderboards/client.py">delete</a>(...) -> DeleteLeaderboardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete leaderboards by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.leaderboards.delete(
    ids=[
        "ids"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Leaderboard IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.leaderboards.<a href="src/trophy/admin/leaderboards/client.py">update</a>(...) -> UpdateLeaderboardsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update leaderboards by ID. Updating `status` behaves the same as activating, scheduling, deactivating, or finishing a leaderboard in the dashboard.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateLeaderboardRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.leaderboards.update(
    request=[
        UpdateLeaderboardRequestItem(
            id="550e8400-e29b-41d4-a716-446655440100",
            name="Monthly Revenue Champions",
            description="Ranked by monthly revenue",
            status="active",
        ),
        UpdateLeaderboardRequestItem(
            id="550e8400-e29b-41d4-a716-446655440101",
            status="finished",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateLeaderboardsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.leaderboards.<a href="src/trophy/admin/leaderboards/client.py">get</a>(...) -> AdminLeaderboard</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a leaderboard by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.leaderboards.get(
    id="550e8400-e29b-41d4-a716-446655440100",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the leaderboard to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Streaks
<details><summary><code>client.admin.streaks.<a href="src/trophy/admin/streaks/client.py">restore</a>(...) -> RestoreStreaksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Restore streaks for multiple users to the maximum previously achieved streak length found within the current restore window: the last 90 days for daily streaks, weekly periods starting with the week containing the start of the current calendar year for weekly streaks, and monthly periods starting at the beginning of the previous calendar year for monthly streaks.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment
from trophy.admin.streaks import RestoreStreaksRequestUsersItem

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.streaks.restore(
    users=[
        RestoreStreaksRequestUsersItem(
            id="user-123",
        ),
        RestoreStreaksRequestUsersItem(
            id="user-456",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**users:** `typing.List[RestoreStreaksRequestUsersItem]` — Array of users to restore streaks for. Maximum 100 users per request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.streaks.<a href="src/trophy/admin/streaks/client.py">reset</a>(...) -> ResetStreaksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reset the current streak to zero for multiple users.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment
from trophy.admin.streaks import ResetStreaksRequestUsersItem

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.streaks.reset(
    users=[
        ResetStreaksRequestUsersItem(
            id="user-123",
        ),
        ResetStreaksRequestUsersItem(
            id="user-456",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**users:** `typing.List[ResetStreaksRequestUsersItem]` — Array of users to reset streaks for. Maximum 100 users per request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin BrandKit
<details><summary><code>client.admin.brand_kit.<a href="src/trophy/admin/brand_kit/client.py">get</a>() -> AdminBrandKit</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the brand kit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.brand_kit.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.brand_kit.<a href="src/trophy/admin/brand_kit/client.py">update</a>(...) -> AdminBrandKit</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the brand kit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, AdminDestination
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.brand_kit.update(
    app_description="A language learning app for adults.",
    never_say=[
        "cheat"
    ],
    destinations=[
        AdminDestination(
            url="https://app.example.com/lessons",
            description="Every lesson, for messages about learning.",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_name:** `typing.Optional[str]` — The name of the app or platform.
    
</dd>
</dl>

<dl>
<dd>

**app_url:** `typing.Optional[str]` — The URL of the app or platform.
    
</dd>
</dl>

<dl>
<dd>

**app_description:** `typing.Optional[str]` — What the app is and who uses it, or `null` to clear it.
    
</dd>
</dl>

<dl>
<dd>

**logo:** `typing.Optional[UpdateAdminBrandKitRequestLogo]` — Company logo, or `null` to clear it.
    
</dd>
</dl>

<dl>
<dd>

**app_icon:** `typing.Optional[UpdateAdminBrandKitRequestAppIcon]` — App icon, or `null` to clear it.
    
</dd>
</dl>

<dl>
<dd>

**brand_color:** `typing.Optional[str]` — Primary brand color as hex (`#RGB` or `#RRGGBB`), `rgb(r,g,b)`, or `rgba(r,g,b,a)`.
    
</dd>
</dl>

<dl>
<dd>

**font:** `typing.Optional[AdminFontFamily]` 
    
</dd>
</dl>

<dl>
<dd>

**voice_examples:** `typing.Optional[typing.List[AdminVoiceExample]]` — Messages whose tone agents match, replacing the current ones.
    
</dd>
</dl>

<dl>
<dd>

**emoji:** `typing.Optional[bool]` — Whether agents can use emoji.
    
</dd>
</dl>

<dl>
<dd>

**never_say:** `typing.Optional[typing.List[str]]` — Phrases agents never use, replacing the current ones.
    
</dd>
</dl>

<dl>
<dd>

**user_attributes:** `typing.Optional[typing.Dict[str, str]]` — What user attributes mean, keyed by attribute key, replacing the current ones.
    
</dd>
</dl>

<dl>
<dd>

**destinations:** `typing.Optional[typing.List[AdminDestination]]` — Pages agents can link to, replacing the current ones.
    
</dd>
</dl>

<dl>
<dd>

**assets:** `typing.Optional[typing.List[AdminAsset]]` — Images agents can show in emails, replacing the current ones.
    
</dd>
</dl>

<dl>
<dd>

**billing_url:** `typing.Optional[str]` — The URL where users manage their subscription, or `null` to clear it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Settings
<details><summary><code>client.admin.settings.<a href="src/trophy/admin/settings/client.py">get</a>() -> AdminSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get experimentation, aggregation and currency settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.settings.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.settings.<a href="src/trophy/admin/settings/client.py">update</a>(...) -> AdminSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update experimentation, aggregation and currency settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateAdminSettingsExperimentation
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.settings.update(
    experimentation=UpdateAdminSettingsExperimentation(
        control_ratio=10,
        user_activation_window=14,
    ),
    aggregation_period="weekly",
    currency="USD",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**experimentation:** `typing.Optional[UpdateAdminSettingsExperimentation]` 
    
</dd>
</dl>

<dl>
<dd>

**aggregation_period:** `typing.Optional[AdminAggregationPeriod]` 
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[AdminCurrency]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin ApplicationApiKeys
<details><summary><code>client.admin.application_api_keys.<a href="src/trophy/admin/application_api_keys/client.py">create</a>(...) -> CreateApplicationKeysResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create application API keys scoped to specific users. Each key can only perform operations on behalf of the user it was created for.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateApplicationKeyRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.application_api_keys.create(
    request=[
        CreateApplicationKeyRequestItem(
            user_id="user_123",
        ),
        CreateApplicationKeyRequestItem(
            user_id="user_456",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateApplicationKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.application_api_keys.<a href="src/trophy/admin/application_api_keys/client.py">delete</a>(...) -> DeleteApplicationKeysResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete application API keys by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.application_api_keys.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Application API key IDs (UUIDs returned at creation time). Repeat the query param or provide a comma-separated list. Maximum 100 IDs per request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Environments
<details><summary><code>client.admin.environments.<a href="src/trophy/admin/environments/client.py">list</a>() -> ListEnvironmentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List active environments.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.environments.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Tenants
<details><summary><code>client.admin.tenants.<a href="src/trophy/admin/tenants/client.py">list</a>(...) -> ListTenantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List tenants in the current environment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.tenants.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.tenants.<a href="src/trophy/admin/tenants/client.py">create</a>(...) -> CreateTenantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create tenants.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateTenantRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.tenants.create(
    request=[
        CreateTenantRequestItem(
            customer_id="customer_12345",
            name="Acme Corp",
        ),
        CreateTenantRequestItem(
            customer_id="customer_67890",
            name="Globex Inc",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateTenantsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.tenants.<a href="src/trophy/admin/tenants/client.py">delete</a>(...) -> DeleteTenantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete tenants by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.tenants.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000",
        "550e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Tenant IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.tenants.<a href="src/trophy/admin/tenants/client.py">update</a>(...) -> UpdateTenantsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update tenants by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateTenantRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.tenants.update(
    request=[
        UpdateTenantRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            name="Acme Corporation",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdateTenantsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.tenants.<a href="src/trophy/admin/tenants/client.py">get</a>(...) -> AdminTenant</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a tenant by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.tenants.get(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The UUID of the tenant to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Points Systems
<details><summary><code>client.admin.points.systems.<a href="src/trophy/admin/points/systems/client.py">list</a>(...) -> ListPointsSystemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List points systems.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.systems.list(
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.systems.<a href="src/trophy/admin/points/systems/client.py">create</a>(...) -> CreatePointsSystemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create points systems. Optionally include sub-entities (levels, boosts, triggers) in each system payload to create them alongside the system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreatePointsSystemRequestItem, CreatePointsLevelRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.systems.create(
    request=[
        CreatePointsSystemRequestItem(
            name="XP",
            key="xp",
            description="Experience points",
            levels=[
                CreatePointsLevelRequestItem(
                    name="Bronze",
                    key="bronze",
                    points=100,
                ),
                CreatePointsLevelRequestItem(
                    name="Silver",
                    key="silver",
                    points=500,
                )
            ],
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreatePointsSystemsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.systems.<a href="src/trophy/admin/points/systems/client.py">delete</a>(...) -> DeletePointsSystemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete points systems by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.systems.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — The IDs of the points systems to delete.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.systems.<a href="src/trophy/admin/points/systems/client.py">update</a>(...) -> UpdatePointsSystemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update points systems by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdatePointsSystemRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.systems.update(
    request=[
        UpdatePointsSystemRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            name="New Name",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UpdatePointsSystemsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.systems.<a href="src/trophy/admin/points/systems/client.py">get</a>(...) -> AdminPointsSystem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a points system by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.systems.get(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Points Boosts
<details><summary><code>client.admin.points.boosts.<a href="src/trophy/admin/points/boosts/client.py">list</a>(...) -> ListPointsBoostsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List points boosts for a system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.boosts.list(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of results to return (1-100, default 10).
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of results to skip for pagination (default 0).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.boosts.<a href="src/trophy/admin/points/boosts/client.py">create</a>(...) -> CreatePointsBoostsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create points boosts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreatePointsBoostRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.boosts.create(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        CreatePointsBoostRequestItem(
            user_id="user-123",
            name="Double XP Weekend",
            start="2024-01-01",
            end="2024-01-03",
            multiplier=2,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CreatePointsBoostsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.boosts.<a href="src/trophy/admin/points/boosts/client.py">delete</a>(...) -> DeletePointsBoostsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete multiple points boosts by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.boosts.delete(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    ids=[
        "ids"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — A list of up to 100 boost IDs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.boosts.<a href="src/trophy/admin/points/boosts/client.py">update</a>(...) -> PatchPointsBoostsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update multiple points boosts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, PatchPointsBoostsRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.boosts.update(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        PatchPointsBoostsRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
            name="Updated Boost Name",
            multiplier=3,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request:** `PatchPointsBoostsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.boosts.<a href="src/trophy/admin/points/boosts/client.py">get</a>(...) -> AdminPointsBoost</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a single points boost by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.boosts.get(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    id="660f9500-f30c-42e5-b827-557766550001",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The UUID of the points boost.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Points Levels
<details><summary><code>client.admin.points.levels.<a href="src/trophy/admin/points/levels/client.py">list</a>(...) -> ListPointsLevelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List points levels for a system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.levels.list(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of records to return.
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of records to skip from the start of the list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.levels.<a href="src/trophy/admin/points/levels/client.py">create</a>(...) -> CreatePointsLevelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create points levels.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreatePointsLevelRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.levels.create(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        CreatePointsLevelRequestItem(
            name="Bronze",
            key="bronze",
            points=100,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CreatePointsLevelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.levels.<a href="src/trophy/admin/points/levels/client.py">delete</a>(...) -> DeletePointsLevelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete multiple points levels by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.levels.delete(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    ids=[
        "ids"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Comma-separated list of level UUIDs to delete.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.levels.<a href="src/trophy/admin/points/levels/client.py">update</a>(...) -> PatchPointsLevelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update multiple points levels. Each item must include an ID. `key` cannot be changed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, PatchPointsLevelsRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.levels.update(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        PatchPointsLevelsRequestItem(
            id="550e8400-e29b-41d4-a716-446655440000",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request:** `PatchPointsLevelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.levels.<a href="src/trophy/admin/points/levels/client.py">get</a>(...) -> AdminPointsLevel</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a single points level by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.levels.get(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    id="660f9500-f30c-42e5-b827-557766550001",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The UUID of the points level.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Points Triggers
<details><summary><code>client.admin.points.triggers.<a href="src/trophy/admin/points/triggers/client.py">list</a>(...) -> ListPointsTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List points triggers for a system.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.triggers.list(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of results to return (1-100, default 10).
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of results to skip for pagination (default 0).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.triggers.<a href="src/trophy/admin/points/triggers/client.py">create</a>(...) -> CreatePointsTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create points triggers in bulk.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreatePointsTriggerRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.triggers.create(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        CreatePointsTriggerRequestItem(
            type="metric",
            points=10,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CreatePointsTriggersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.triggers.<a href="src/trophy/admin/points/triggers/client.py">delete</a>(...) -> DeletePointsTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete points triggers by ID. Maximum 100 trigger IDs per request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.triggers.delete(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    ids=[
        "550e8400-e29b-41d4-a716-446655440000"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Trigger IDs to delete. Can be repeated or comma-separated.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.triggers.<a href="src/trophy/admin/points/triggers/client.py">update</a>(...) -> PatchPointsTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update points triggers in bulk. Maximum 100 triggers per request. Only provided fields are updated; omitted fields are preserved.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, PatchPointsTriggersRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.triggers.update(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        PatchPointsTriggersRequestItem(
            id="id",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**request:** `PatchPointsTriggersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.points.triggers.<a href="src/trophy/admin/points/triggers/client.py">get</a>(...) -> AdminPointsTrigger</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a single points trigger by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.points.triggers.get(
    system_id="550e8400-e29b-41d4-a716-446655440000",
    id="660f9500-f30c-42e5-b827-557766550001",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**system_id:** `str` — The UUID of the points system.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The UUID of the points trigger.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Rewards Triggers
<details><summary><code>client.admin.rewards.triggers.<a href="src/trophy/admin/rewards/triggers/client.py">list</a>(...) -> ListRewardTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List triggers for a reward. Active triggers are listed first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.triggers.list(
    reward_id="550e8400-e29b-41d4-a716-446655440000",
    limit=1,
    skip=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reward_id:** `str` — The UUID of the reward.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of results to return (1-100, default 10).
    
</dd>
</dl>

<dl>
<dd>

**skip:** `typing.Optional[int]` — Number of results to skip for pagination (default 0).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.triggers.<a href="src/trophy/admin/rewards/triggers/client.py">create</a>(...) -> CreateRewardTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create reward triggers in bulk. Maximum 100 triggers per request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, CreateRewardTriggerRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.triggers.create(
    reward_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        CreateRewardTriggerRequestItem(
            type="metric",
            metric_id="990c2800-c63f-45b8-e15a-88aa99880004",
            metric_threshold=10,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reward_id:** `str` — The UUID of the reward.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CreateRewardTriggersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.triggers.<a href="src/trophy/admin/rewards/triggers/client.py">delete</a>(...) -> DeleteRewardTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete reward triggers by ID. Maximum 100 trigger IDs per request. A reward with no triggers is not awarded until a trigger is added.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.triggers.delete(
    reward_id="550e8400-e29b-41d4-a716-446655440000",
    ids=[
        "880b1700-b52e-44a7-d049-779988770003"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reward_id:** `str` — The UUID of the reward.
    
</dd>
</dl>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Trigger IDs to delete. Can be repeated or comma-separated.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.triggers.<a href="src/trophy/admin/rewards/triggers/client.py">update</a>(...) -> UpdateRewardTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update reward triggers in bulk. Maximum 100 triggers per request. Only provided fields are updated; omitted fields are preserved. A trigger keeps its ID when its criteria change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, UpdateRewardTriggersRequestItem
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.triggers.update(
    reward_id="550e8400-e29b-41d4-a716-446655440000",
    request=[
        UpdateRewardTriggersRequestItem(
            id="880b1700-b52e-44a7-d049-779988770003",
            status="active",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reward_id:** `str` — The UUID of the reward.
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdateRewardTriggersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.rewards.triggers.<a href="src/trophy/admin/rewards/triggers/client.py">get</a>(...) -> AdminRewardTrigger</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a single reward trigger by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.rewards.triggers.get(
    reward_id="550e8400-e29b-41d4-a716-446655440000",
    id="880b1700-b52e-44a7-d049-779988770003",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reward_id:** `str` — The UUID of the reward.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The UUID of the reward trigger.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Streaks Freezes
<details><summary><code>client.admin.streaks.freezes.<a href="src/trophy/admin/streaks/freezes/client.py">create</a>(...) -> CreateStreakFreezesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create streak freezes for multiple users.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment
from trophy.admin.streaks.freezes import CreateStreakFreezesRequestFreezesItem

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.streaks.freezes.create(
    freezes=[
        CreateStreakFreezesRequestFreezesItem(
            user_id="user-123",
        ),
        CreateStreakFreezesRequestFreezesItem(
            user_id="user-456",
        ),
        CreateStreakFreezesRequestFreezesItem(
            user_id="user-123",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**freezes:** `typing.List[CreateStreakFreezesRequestFreezesItem]` — Array of freezes to create. Maximum 100 freezes per request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Streaks Pauses
<details><summary><code>client.admin.streaks.pauses.<a href="src/trophy/admin/streaks/pauses/client.py">create</a>(...) -> CreateStreakPausesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create streak pauses for multiple users. A pause covers a specific date range and maintains the user's streak length during that range instead of ending the streak. Start dates in the past are rejected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment
from trophy.admin.streaks.pauses import CreateStreakPausesRequestPausesItem

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.streaks.pauses.create(
    pauses=[
        CreateStreakPausesRequestPausesItem(
            user_id="user-123",
            start="2026-08-20",
            end="2026-08-27",
        ),
        CreateStreakPausesRequestPausesItem(
            user_id="user-456",
            start="2026-09-01",
            end="2026-09-07",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pauses:** `typing.List[CreateStreakPausesRequestPausesItem]` — Array of pauses to create. Maximum 100 pauses per request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.streaks.pauses.<a href="src/trophy/admin/streaks/pauses/client.py">delete</a>(...) -> DeleteStreakPausesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete streak pauses by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.streaks.pauses.delete(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000",
        "550e8400-e29b-41d4-a716-446655440001"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Streak pause IDs to delete. Repeat the query param or provide a comma-separated list.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Admin Streaks Settings
<details><summary><code>client.admin.streaks.settings.<a href="src/trophy/admin/streaks/settings/client.py">get</a>() -> StreakSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the organization's streak configuration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.streaks.settings.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.admin.streaks.settings.<a href="src/trophy/admin/streaks/settings/client.py">update</a>(...) -> StreakSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the organization's streak configuration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi, StreakSettingsMetric, UpdateStreakSettingsFreezes
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.admin.streaks.settings.update(
    frequency="daily",
    evaluation_mode="OR",
    customization_enabled=True,
    days_off=[
        0,
        6
    ],
    metrics=[
        StreakSettingsMetric(
            key="words-written",
            threshold=500,
        )
    ],
    freezes=UpdateStreakSettingsFreezes(
        start_count=1,
        max_count=2,
        auto_earn_interval=7,
        auto_earn_amount=1,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**frequency:** `typing.Optional[AdminStreakFrequency]` 
    
</dd>
</dl>

<dl>
<dd>

**evaluation_mode:** `typing.Optional[AdminStreakEvaluationMode]` 
    
</dd>
</dl>

<dl>
<dd>

**customization_enabled:** `typing.Optional[bool]` — Whether users can override streak evaluation mode, metric thresholds, and days off via preferences.
    
</dd>
</dl>

<dl>
<dd>

**days_off:** `typing.Optional[typing.List[int]]` — Days of the week that do not count toward the daily streak. A non-empty array is only allowed when the resulting frequency is `daily`. Changing frequency away from `daily` clears stored days off even when this field is omitted.
    
</dd>
</dl>

<dl>
<dd>

**metrics:** `typing.Optional[typing.List[StreakSettingsMetric]]` — Replacement list of streak metrics. Keys must be unique and must exist on the organization.
    
</dd>
</dl>

<dl>
<dd>

**freezes:** `typing.Optional[UpdateStreakSettingsFreezes]` — Replacement freeze configuration, or `null` to disable freezes.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users PersonalBests
<details><summary><code>client.users.personal_bests.<a href="src/trophy/users/personal_bests/client.py">streak</a>(...) -> PersonalBestStreakResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a user's longest streak.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from trophy import TrophyApi
from trophy.environment import TrophyApiEnvironment

client = TrophyApi(
    api_key="<value>",
    sdk_version="<X-SDK-VERSION>",
    environment=TrophyApiEnvironment.PRODUCTION,
)

client.users.personal_bests.streak(
    id="userId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — ID of the user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>


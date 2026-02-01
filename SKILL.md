---
name: open-linkedin-skills
description: Work with the open-linkedin-api Python library to access LinkedIn data programmatically. Use when you need a method-by-method reference for profiles, posts, comments, reactions, messaging, connections, and jobs via open-linkedin-api.
---

# Open LinkedIn Skills (open-linkedin-api)

## Overview

Use this skill when you need to automate LinkedIn data access with `open-linkedin-api` and want a concise reference to every method in the `Linkedin` class.

## Quick start

```bash
pip install open-linkedin-api
```

```python
from open_linkedin_api import Linkedin
api = Linkedin("email@example.com", "password")
```

## Notes

- This is an **unofficial** LinkedIn API. Use at your own risk and follow LinkedIn’s terms.
- Endpoints can change; expect breakages and rate limiting.

## Method reference (Linkedin class)

### Core / internal helpers

- `__init__` — Initialize client, auth, and default settings.
- `_fetch` — Internal GET request helper to LinkedIn endpoints.
- `_post` — Internal POST request helper to LinkedIn endpoints.
- `_cookies` — Return current session cookies.
- `_headers` — Build request headers.
- `track` — Send a tracking event to `/li/track` (internal analytics).

### Profiles

- `get_profile` — Fetch profile data by public ID or URN.
- `get_profile_contact_info` — Fetch contact info for a profile.
- `get_profile_skills` — Fetch listed skills for a profile.
- `get_profile_experiences` — Fetch experiences (alt structure vs `get_profile`).
- `get_profile_connections` — Fetch connections for a profile.
- `get_profile_updates` — Fetch profile activity/newsfeed updates.
- `get_profile_posts` — Fetch posts for a profile.
- `get_profile_privacy_settings` — Fetch privacy settings for a profile.
- `get_profile_member_badges` — Fetch member badges for a profile.
- `get_profile_network_info` — Fetch network stats (followers, distance, etc.).
- `get_current_profile_views` — Fetch profile view stats.
- `get_user_profile` — Fetch the current (authenticated) user’s profile.

### Search

- `search` — Generic LinkedIn search with custom params.
- `search_people` — Search people with filters.
- `search_companies` — Search companies by keywords.
- `search_jobs` — Search jobs with filters.

### Companies & schools

- `get_company` — Fetch company data by public ID.
- `get_company_updates` — Fetch company updates/news.
- `follow_company` — Follow/unfollow a company by state URN.
- `get_school` — Fetch school entity data.

### Feed / posts / reactions / comments

- `_get_list_feed_posts_and_list_feed_urns` — Internal helper to fetch feed posts + URNs.
- `get_feed_posts` — Fetch feed posts (recent), with offsets and promoted filter.
- `get_post_comments` — Fetch comments for a post URN.
- `get_post_reactions` — Fetch reactions for a post.
- `react_to_post` — React to a post (`LIKE`, `PRAISE`, `APPRECIATION`, `EMPATHY`, `INTEREST`, `ENTERTAINMENT`).

### Messaging

- `get_conversations` — List user conversations.
- `get_conversation` — Fetch a conversation by URN.
- `get_conversation_details` — Fetch message thread details for a profile.
- `send_message` — Send a message to a conversation or recipients.
- `mark_conversation_as_seen` — Mark a conversation as read.

### Invitations & connections

- `get_invitations` — List connection invitations.
- `reply_invitation` — Accept or ignore an invitation.
- `add_connection` — Send a connection request.
- `remove_connection` — Remove a connection.
- `unfollow_entity` — Unfollow an entity by URN.

### Jobs

- `get_job` — Fetch job data by job ID.
- `get_job_skills` — Fetch skills associated with a job.

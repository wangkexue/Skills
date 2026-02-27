---
name: zsxq-scraper
description: Scrape posts from 知识星球 (zsxq.com) communities. Use when: (1) Recording posts from a 知识星球 group, (2) Archiving content from a paid community, (3) Capturing posts from a specific author over a time period. Requires Chrome relay extension for authenticated access to private communities.
---

# 知识星球 Scraper

## Quick Start

1. Start Chrome relay: `browser action=start profile=chrome`
2. Navigate to the 知识星球 group: `browser action=navigate targetUrl=https://wx.zsxq.com/group/<group-id>`
3. Filter by author (optional): Click "只看星主" to show only the owner's posts
4. Scrape posts using browser snapshot

## Workflow

### Step 1: Access the Group

Use Chrome relay (profile=chrome) to access 知识星球:

```
browser action=start profile=chrome
browser action=navigate targetUrl=https://wx.zsxq.com/group/<GROUP_ID>
```

### Step 2: Filter Posts

- Click "只看星主" to filter by owner
- Use date filters in sidebar to limit by time range

### Step 3: Capture Content

Take snapshots and extract text:

```
browser action=snapshot profile=chrome targetId=<targetId>
```

### Step 4: Save to Notes

Create a markdown file with the captured posts:

```markdown
# {作者} 星球 posts {日期}

> Source: 知识星球 {星球名} (https://wx.zsxq.com/group/{group_id})
> Date range: {start_date} - {end_date}

---

## {日期}

### {时间} - {标题}
{正文内容}

![img: {图片描述}]
```

### Step 5: Sync to Obsidian

Copy to Obsidian vault:

```bash
cp "笔记.md" "/path/to/obsidian/vault/"
```

## Tips

- Posts with images have `img` refs in snapshot - add `![img: description]` placeholders
- 知识星球 requires authentication - use Chrome relay for paid communities
- Screenshot captures the feed view; individual post images need manual capture
- Large groups may need pagination - scroll and take multiple snapshots

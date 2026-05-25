# WordPress AI Tools: Your Complete User Guide


## Welcome! This Guide is For You

If you're using an AI assistant to help manage your WordPress website, you're in the right place. This guide explains every tool available to you in plain English—no technical background required.

**What you'll learn:**
- What each tool does and when to use it
- What information you need to provide
- Practical examples for common tasks
- Tips to avoid common mistakes

---

## Quick Overview: What Can These Tools Do?

Think of these tools as your assistant's hands for working with WordPress. They can help you:

| Task | What It Means For You |
|------|----------------------|
| **Create Posts** | Draft blog articles that you can review later |
| **Create Pages** | Build website pages (About, Contact, Services, etc.) |
| **Organize Content** | Create categories and tags to keep content organized |
| **Publish Content** | Turn drafts into live pages with one click |
| **Update Content** | Make changes to existing posts and pages |
| **Find Content** | Search through all your posts and pages |

---

## POSTS TOOLS

Your blog articles, news updates, and any content that appears in your blog section.

### 📝 Create a New Post

**Tool Name:** `create_post`

**When to use it:** You want to add a new blog article.

**What to tell your AI assistant:**

| Information | What to Provide | Is Required? | Example |
|-------------|-----------------|--------------|---------|
| **Title** | The headline of your post | ✅ Yes | "10 Tips for Better Sleep" |
| **Content** | The main text of your article | ✅ Yes | "Getting good sleep is important..." (can include HTML) |
| **Status** | Draft (save for later) or Publish (live immediately) | Optional | "draft" |
| **Excerpt** | A short summary or teaser | Optional | "Learn simple habits that improve your sleep quality starting tonight." |
| **Categories** | Which category/section this belongs to | Optional | "Health", "Wellness" (provide names or IDs) |
| **Tags** | Keywords to help readers find this post | Optional | "sleep", "health tips", "wellness" |
| **Author** | Who wrote this (if you have multiple authors) | Optional | "Jane Smith" |

**Example conversation with your AI:**
> "Please create a blog post titled '5 Ways to Boost Productivity' with content about time management techniques. Save it as a draft in the Productivity category."

---

### 📋 View Your Posts

**Tool Name:** `list_posts`

**When to use it:** You want to see all your posts or search for specific ones.

**What you can ask for:**

| Filter | How to Use It | Example |
|--------|---------------|---------|
| **Search** | Find posts containing specific words | "Show me posts about 'marketing'" |
| **Status** | Only see published or draft posts | "Show me only draft posts" |
| **Category** | Posts in a specific category | "Show me posts in 'News' category" |
| **Tag** | Posts with a specific tag | "Show me posts tagged 'tutorial'" |
| **Author** | Posts by a specific person | "Show me posts by John" |
| **How Many** | Limit how many results you see | "Show me 10 posts" |
| **Sort By** | Change the order | "Sort by date, newest first" |

**Example conversations:**
> "Show me all my published blog posts"
> "Find draft posts that contain 'summer sale'"
> "Show me the 5 most recent posts in the Recipes category"

---

### 📄 Read a Specific Post

**Tool Name:** `get_post`

**When to use it:** You want to see the full details of one specific post.

**What to provide:**
- **Post ID** – The unique number of the post (if you don't know it, ask AI to list posts first)

**Example conversation:**
> "Show me the details for post number 42"

---

### ✏️ Update an Existing Post

**Tool Name:** `update_post`

**When to use it:** You want to make changes to a post you've already created.

**What you can change:** Same options as creating a post (title, content, categories, tags, etc.)

**Example conversations:**
> "Update post 123 to add 'Updated for 2026' to the title"
> "Change the content of post 456 to the new text I'll provide"
> "Add the 'Featured' tag to post 789"

---

### 🗑️ Delete a Post

**Tool Name:** `delete_post`

**When to use it:** You want to remove a post.

**What to provide:**
- **Post ID** – Which post to delete
- **Force delete** – "Yes" to permanently delete, "No" to move to trash (recommended: No)

**Example conversations:**
> "Delete post 100 (move to trash please)"
> "Permanently delete post 200"

**⚠️ Important:** Always ask to move to trash first! You can recover from trash, but permanent deletion cannot be undone.

---

### 👀 View Draft Posts

**Tool Name:** `list_draft_posts`

**When to use it:** You want to see all posts that are saved but not yet published.

**Example conversation:**
> "Show me all my draft posts so I can review them"

---

### 🚀 Publish a Draft Post

**Tool Name:** `publish_post`

**When to use it:** You have a draft ready to go live.

**What to provide:**
- **Post ID** – Which draft to publish

**Example conversation:**
> "Publish draft post 156"

---

### 🚀 Publish Multiple Drafts at Once

**Tool Name:** `publish_bulk_posts`

**When to use it:** You have several drafts ready to publish simultaneously.

**What to provide:**
- **Post IDs** – List of draft post numbers

**Example conversation:**
> "Publish posts 101, 102, and 103 all at once"

---

### 🚀 Publish ALL Drafts

**Tool Name:** `publish_all_drafts`

**When to use it:** You want to publish every draft on your site.

**⚠️ Important:** Use with caution! This publishes ALL drafts, not just the ones you select.

**Example conversation:**
> "Publish all my draft posts"

**💡 Tip:** Before using this, ask to "show me all draft posts" so you can confirm what will be published.

---

## PAGES TOOLS

Pages are different from posts—pages are static content like your About page, Contact page, or Services page.

### 📝 Create a New Page

**Tool Name:** `create_page`

**When to use it:** You want to add a new page to your website.

**What to tell your AI assistant:**

| Information | What to Provide | Is Required? | Example |
|-------------|-----------------|--------------|---------|
| **Title** | The page name | ✅ Yes | "About Us" |
| **Content** | The text on the page | ✅ Yes | "Our company was founded in..." |
| **Status** | Draft or Publish | Optional | "publish" |
| **Parent Page** | Make this a sub-page of another page | Optional | "Services" (makes it "Services/Web Design") |
| **Menu Order** | Position in navigation menu | Optional | 1 (shows first) |
| **Excerpt** | Short summary | Optional | "Learn about our company history" |

**Example conversation:**
> "Create a page called 'Contact Us' with our email and phone number. Please publish it and add it to the main menu."

---

### 📋 View Your Pages

**Tool Name:** `list_pages`

**When to use it:** You want to see all pages on your site.

**What you can ask for:** Similar to posts—search, filter by status, sort order

**Example conversations:**
> "Show me all my pages"
> "Find pages that contain 'contact'"

---

### ✏️ Update a Page

**Tool Name:** `update_page`

**When to use it:** You need to change page content or settings.

**Example conversation:**
> "Update the Contact page with our new phone number"

---

### 👀 View Draft Pages

**Tool Name:** `list_draft_pages`

**When to use it:** See all pages that are drafts.

**Example conversation:**
> "Show me draft pages that need review"

---

### 🚀 Publish Draft Pages

**Tool Name:** `publish_page`, `publish_bulk_pages`, `publish_all_draft_pages`

**When to use it:** Same as posts—publish one, multiple, or all draft pages.

**Example conversation:**
> "Publish the Services page draft"

---

## CATEGORIES TOOLS

Categories help organize your posts into sections (like "News," "Tutorials," "Recipes").

### ➕ Create a Category

**Tool Name:** `create_category`

**When to use it:** You want to create a new section for your posts.

**What to tell your AI:**

| Information | What to Provide | Is Required? | Example |
|-------------|-----------------|--------------|---------|
| **Name** | Category name | ✅ Yes | "Travel Tips" |
| **Description** | What this category is about | Optional | "Travel advice and recommendations" |
| **Parent Category** | Make this a sub-category | Optional | "Travel" (creates "Travel/Travel Tips") |

**Example conversation:**
> "Create a category called 'Healthy Recipes' with a description about nutritious meals"

---

### 📋 View Categories

**Tool Name:** `list_categories`

**When to use it:** See all your categories.

**Example conversation:**
> "Show me all my categories"

---

### ✏️ Update a Category

**Tool Name:** `update_category`

**When to use it:** Change category name, description, or parent.

**Example conversation:**
> "Rename the 'Blog' category to 'Articles'"

---

## TAGS TOOLS

Tags are like keywords that help describe your posts in more detail.

### ➕ Create a Tag

**Tool Name:** `create_tag`

**When to use it:** You want to create a new tag for your posts.

**What to tell your AI:**

| Information | What to Provide | Is Required? | Example |
|-------------|-----------------|--------------|---------|
| **Name** | Tag name | ✅ Yes | "vegan" |
| **Description** | What this tag is for | Optional | "Vegan recipes and tips" |

**Example conversation:**
> "Create a tag called 'video-tutorial' for my tutorial posts"

---

### 📋 View Tags

**Tool Name:** `list_tags`

**When to use it:** See all your tags.

**Example conversation:**
> "Show me all my tags"

---

## REAL-WORLD EXAMPLES

Here are complete conversations you might have with your AI assistant:

### Example 1: Publishing a Weekly Blog Post

> **You:** "Create a blog post with this title: '5 Morning Routines of Successful Entrepreneurs'. Here's the content: [paste content]. Add it to the 'Business' category and tag it with 'productivity' and 'success'. Save it as a draft."
>
> **AI:** Creates the draft and confirms the post number.
>
> **You:** "Great! Now publish it."

### Example 2: Creating a New Service Page

> **You:** "Create a new page called 'Web Design Services'. The content should describe our web design packages: basic at $500, professional at $1500, and enterprise at $3000. Make it a sub-page under 'Services' and publish it."

### Example 3: Content Review Workflow

> **You:** "Show me all draft posts."
>
> **AI:** Lists all drafts with titles and dates.
>
> **You:** "Publish posts 25 and 27, but delete post 26."

### Example 4: Reorganizing Content

> **You:** "Create a category called '2026' and move all posts tagged 'new' into that category."

### Example 5: Quick Website Update

> **You:** "Update the About page. Change the phone number to 555-0123 and add our new email address: hello@company.com"

---

## COMMON QUESTIONS

### What's the difference between a post and a page?

**Posts:** Blog articles, news, updates—appear in your blog feed, organized by date, can have categories and tags.

**Pages:** Static content like About, Contact, Services—standalone pages, not dated, not part of your blog.

### Should I save as draft or publish immediately?

**Save as draft** when:
- You want to review it later
- It's not ready for the public
- Someone else needs to approve it
- You're scheduling content for later

**Publish immediately** when:
- It's urgent news
- You've already reviewed it
- You're the only approver

### What if I make a mistake?

Don't worry! Here's what to do:

| Mistake | Solution |
|---------|----------|
| Published too early | Change post back to draft status |
| Wrong content | Update the post with correct content |
| Deleted by accident | Check trash—posts stay there for 30 days |
| Wrong category/tag | Update the post with correct ones |

### Can I undo things?

- **Drafts:** Can be updated or deleted anytime
- **Published posts:** Can be unpublished (changed back to draft)
- **Deleted items:** Recoverable from trash for 30 days
- **Categories/Tags:** Can be renamed or deleted (content won't be deleted)

---

## TIPS FOR BEST RESULTS

### ✅ DO:
- Be specific about titles and content
- Use drafts for review before publishing
- Keep similar content in the same category
- Use descriptive tags to help readers find content
- Review before bulk publishing

### ❌ DON'T:
- Publish all drafts without reviewing first
- Create duplicate categories or tags
- Delete anything permanently without checking trash first
- Use too many categories (keeps things simpler with fewer)

---

## TROUBLESHOOTING

### "I can't find my post"
- Try: "Show me all posts including drafts"
- Check: It might be in a different category than expected
- Search: Use specific words from the title

### "The AI says it can't do something"
- This usually means permission settings need adjustment
- Contact your website administrator for access

### "Changes aren't showing up"
- Clear your browser cache
- Wait a few minutes (sometimes there's a delay)
- Check if you're looking at the correct website

---

## NEED MORE HELP?

If something isn't working as expected:

1. **Check your connection** – Make sure the AI can reach your WordPress site
2. **Verify permissions** – Ensure your WordPress user has the right access level
3. **Contact support** – Reach out to your website administrator

---

**Happy publishing!** 🎉

These tools are designed to make managing your WordPress site easier and faster. With practice, you'll be creating and managing content like a pro!

---

> **Note:** This document was generated by AI. AI can make mistakes. Please verify all information and report any inaccuracies found in the repository.


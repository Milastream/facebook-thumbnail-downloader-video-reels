[Facebook Thumbnail Downloader Video Reels](https://apify.com/alpha-scraper/facebook-thumbnail-downloader-video-reels?fpr=data)

---

# 🎯 Facebook Thumbnail Downloader Video & Reels

**Scrape Facebook videos and reels effortlessly! Extract video metadata, select preferred thumbnail resolution, get all available thumbnails, and view video quality, format, and file info. Perfect for marketers, researchers, and media projects.**

---

## 🌟 Overview

The **Facebook Video/Reel Scraper Actor** allows you to extract metadata, thumbnail URLs, video quality, and format details from Facebook videos and reels with ease.

Whether you have standard Facebook video URLs or share links, this actor can process them all and provide a clean, structured dataset.

This is perfect for marketers, content managers, researchers, or developers who need detailed metadata of Facebook videos for analysis, cataloging, or media projects.

---

## 📝 Features

- Supports **both Facebook video and reel URLs** (standard URLs & share links).
- Choose **preferred thumbnail resolution**: 130px, 480px, 720px, or Full size.
- Automatically selects the **best matching thumbnail** based on your preferred resolution.
- Extracts **all available thumbnails** for a video along with width and height.
- Provides **video quality information** including HD/SD, resolution, format ID, and notes.
- Returns **file extension** for the video.
- Handles errors gracefully and logs detailed information for troubleshooting.
- Pushes results to a dataset automatically.

---

## 🎯 Benefits and Advantages

- **Saves Time:** Scrape multiple Facebook video URLs at once without manual downloading.
- **Customizable Output:** Select thumbnail resolution to match your project requirements.
- **Detailed Metadata:** Get all video quality information for analysis or cataloging.
- **Error Handling:** Even if some videos fail, you get detailed error messages for debugging.
- **Easy to Use:** Simple input, straightforward output, and clear logs.

---

## 📂 Input Schema

### 1. Thumbnail Resolution 🖼️

- **Field:** `thumbnail_resolution`
- **Type:** String (select)
- **Description:** Choose your preferred resolution for the thumbnail.
- **Options:**

- 130px
- 480px
- 720px
- Full size
- **Default:** Full size

### 2. Facebook Video/Post URLs 🟢

- **Field:** `post_urls`
- **Type:** Array
- **Description:** List of Facebook video or post URLs. Supports standard URLs and share links.

**Example:**

```
[
  { "url": "https://web.facebook.com/watch/?v=783325287492075" },
  { "url": "https://www.facebook.com/share/v/19rwZLYMnG/" }
]
```

### 3. Facebook Reel URLs 🔵

- **Field:** `reel_urls`
- **Type:** Array
- **Description:** List of Facebook reel URLs. Supports standard URLs and share links.

**Example:**

```
[
  { "url": "https://web.facebook.com/reel/1831270064408357" },
  { "url": "https://www.facebook.com/share/v/1J6aQBAaAd/" }
]
```

> ⚠️ **Note:** You can provide URLs in either `post_urls` or `reel_urls` or both. The actor will process all provided URLs.

---

## 🖥️ Output Schema

For each URL, the actor generates the following structured output:

| Field | Description |
| --- | --- |
| `source url / link` | The original Facebook video or reel URL you provided. |
| `selected thumbnail_url` | The thumbnail URL that best matches your preferred resolution. |
| `format_id` | Human-readable video quality including HD/SD classification, resolution, and format note. |
| `ext` | File extension (e.g., mp4). |
| `all thumbnails` | Array of all available thumbnails for the video with width and height. |
| `error` *(optional)* | Detailed error message if scraping fails. |

**Example Output:**

```
{
  "source url / link": "https://web.facebook.com/watch/?v=783325287492075",
  "selected thumbnail_url": "https://scontent.fbcdn.net/v/t39.24130-6/123456789_1012345678_n.jpg",
  "format_id": "hd - 1280x720 - format:137",
  "ext": "mp4",
  "all thumbnails": [
    { "url": "https://scontent.fbcdn.net/v/t39.24130-6/123456789_1012345678_n.jpg", 
    "width": 720,
     "height": 1280 },
    { "url": "https://scontent.fbcdn.net/v/t39.24130-6/987654321_1012345678_n.jpg", 
    "width": 480, 
    "height": 854 }
  ]
}
```

---

## 🔧 How It Works (User-Friendly)

1. Paste your Facebook **video or reel URLs** in the actor input.
2. Choose a **thumbnail resolution** from the dropdown menu.
3. Run the actor.
4. The actor will:

- Fetch all video/reel metadata.
- Extract all available thumbnails and select the one that best matches your preferred resolution.
- Determine video quality and format.
- Save results in a structured dataset.

> ✅ No coding is required. Just provide URLs and the actor does the rest.

---

## 🧪 Input & Output Example

### Input Example:

```
{
    "post_urls": [
        {
            "url": "https://web.facebook.com/watch/?v=783325287492075"
        },
        {
            "url": "https://www.facebook.com/share/r/1FPB5LtKdD/"
        }
    ],

    "reel_urls": [
        {
            "url": "https://web.facebook.com/reel/1831270064408357"
        },
        {
            "url": "https://www.facebook.com/share/v/1J6aQBAaAd/"
        }
    ],

    "thumbnail_resolution": "Full size"
}
```

### Output Example:

```
[
  {
    "source url / link": "https://web.facebook.com/watch/?v=783325287492075",
    "selected thumbnail_url": "https://scontent-iad3-1.xx.fbcdn.net/v/t15.5256-10/536625016_1422113702239824_8997957425835878271_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=109&ccb=1-7&_nc_sid=be8305&_nc_ohc=xHVAFLUmzhYQ7kNvwGWdkJg&_nc_oc=Adnfsv1bIMcObTH-t5FaTxiq7z9Pjk-kQR1giRfwvC6Js-Z9pPOD3bpvG5MHtiYfT3w&_nc_zt=23&_nc_ht=scontent-iad3-1.xx&_nc_gid=d3_6kgsfbJv3coNJjVs9mQ&oh=00_AfoYMTale6DFwic4PPNJINhgnjxT5nxsUIy7Ua0q9mef6A&oe=69619308",
    "format_id": "format:hd",
    "ext": "mp4",
    "all thumbnails": [
      {
        "url": "https://scontent-iad3-1.xx.fbcdn.net/v/t15.5256-10/536625016_1422113702239824_8997957425835878271_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=109&ccb=1-7&_nc_sid=be8305&_nc_ohc=xHVAFLUmzhYQ7kNvwGWdkJg&_nc_oc=Adnfsv1bIMcObTH-t5FaTxiq7z9Pjk-kQR1giRfwvC6Js-Z9pPOD3bpvG5MHtiYfT3w&_nc_zt=23&_nc_ht=scontent-iad3-1.xx&_nc_gid=d3_6kgsfbJv3coNJjVs9mQ&oh=00_AfoYMTale6DFwic4PPNJINhgnjxT5nxsUIy7Ua0q9mef6A&oe=69619308",
        "width": "",
        "height": ""
      }
    ]
  },
  {
    "source url / link": "https://www.facebook.com/share/r/1FPB5LtKdD/",
    "selected thumbnail_url": "https://scontent-iad3-2.xx.fbcdn.net/v/t51.71878-10/580925915_2222156534951111_2433263775422941820_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=103&ccb=1-7&_nc_sid=50ce42&_nc_ohc=SIfRuQjsaSsQ7kNvwH1j3Yx&_nc_oc=AdkiSQZrdnHLexfgzXdUq3Lvt9xDuYhgmgJmWuCCrPAxjY6veiFjbn3zvGsBwfpbqok&_nc_zt=23&_nc_ht=scontent-iad3-2.xx&_nc_gid=arZM_qFDOJZTvqS-ok6C1Q&oh=00_AfqR2PhM7nJ3k_Yw1ryfz_jnX-2OU2hzWwUIWiCMV7f0pw&oe=69619B4E",
    "format_id": "format:hd",
    "ext": "mp4",
    "all thumbnails": [
      {
        "url": "https://scontent-iad3-2.xx.fbcdn.net/v/t51.71878-10/580925915_2222156534951111_2433263775422941820_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=103&ccb=1-7&_nc_sid=50ce42&_nc_ohc=SIfRuQjsaSsQ7kNvwH1j3Yx&_nc_oc=AdkiSQZrdnHLexfgzXdUq3Lvt9xDuYhgmgJmWuCCrPAxjY6veiFjbn3zvGsBwfpbqok&_nc_zt=23&_nc_ht=scontent-iad3-2.xx&_nc_gid=arZM_qFDOJZTvqS-ok6C1Q&oh=00_AfqR2PhM7nJ3k_Yw1ryfz_jnX-2OU2hzWwUIWiCMV7f0pw&oe=69619B4E",
        "width": "",
        "height": ""
      }
    ]
  },
  {
    "source url / link": "https://web.facebook.com/reel/1831270064408357",
    "selected thumbnail_url": "https://scontent-iad3-1.xx.fbcdn.net/v/t15.5256-10/529773654_1307743380784400_2091905933132907197_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=110&ccb=1-7&_nc_sid=50ce42&_nc_ohc=P725RggRQxwQ7kNvwGBHGya&_nc_oc=AdmeCy1MjUeTydoQdNC5yb_hjCvY8NrVfGmKGpdhS6gE5t34HOpr0Kd7rKj1TWWrxcY&_nc_zt=23&_nc_ht=scontent-iad3-1.xx&_nc_gid=fDtC9_kL6RoHwD9X1TqsOw&oh=00_AfrirwmIGmcb73fN8YZ11ZvkEYaeF4003y8ImuKTke27WQ&oe=6961895C",
    "format_id": "format:hd",
    "ext": "mp4",
    "all thumbnails": [
      {
        "url": "https://scontent-iad3-1.xx.fbcdn.net/v/t15.5256-10/529773654_1307743380784400_2091905933132907197_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=110&ccb=1-7&_nc_sid=50ce42&_nc_ohc=P725RggRQxwQ7kNvwGBHGya&_nc_oc=AdmeCy1MjUeTydoQdNC5yb_hjCvY8NrVfGmKGpdhS6gE5t34HOpr0Kd7rKj1TWWrxcY&_nc_zt=23&_nc_ht=scontent-iad3-1.xx&_nc_gid=fDtC9_kL6RoHwD9X1TqsOw&oh=00_AfrirwmIGmcb73fN8YZ11ZvkEYaeF4003y8ImuKTke27WQ&oe=6961895C",
        "width": "",
        "height": ""
      }
    ]
  },
  {
    "source url / link": "https://www.facebook.com/share/v/1J6aQBAaAd/",
    "selected thumbnail_url": "https://scontent-iad3-2.xx.fbcdn.net/v/t15.5256-10/605427236_2021863158604349_6788215007003440390_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=100&ccb=1-7&_nc_sid=be8305&_nc_ohc=MEgWldVCQTcQ7kNvwHHCxFM&_nc_oc=AdmEedydcU2pkl90X9j8VwNSmYk79WuzCQzjyd3XYMKdEUhUtWPV8wtE_mwathVXy8g&_nc_zt=23&_nc_ht=scontent-iad3-2.xx&_nc_gid=qsni2dWbJEpVGYHu8GlRkg&oh=00_Afop1fo-tzIQBYFoJqxv33yiW7D1Zr811NeCoDcUzXSSUQ&oe=6961859A",
    "format_id": "format:hd",
    "ext": "mp4",
    "all thumbnails": [
      {
        "url": "https://scontent-iad3-2.xx.fbcdn.net/v/t15.5256-10/605427236_2021863158604349_6788215007003440390_n.jpg?stp=dst-jpg_s960x960_tt6&_nc_cat=100&ccb=1-7&_nc_sid=be8305&_nc_ohc=MEgWldVCQTcQ7kNvwHHCxFM&_nc_oc=AdmEedydcU2pkl90X9j8VwNSmYk79WuzCQzjyd3XYMKdEUhUtWPV8wtE_mwathVXy8g&_nc_zt=23&_nc_ht=scontent-iad3-2.xx&_nc_gid=qsni2dWbJEpVGYHu8GlRkg&oh=00_Afop1fo-tzIQBYFoJqxv33yiW7D1Zr811NeCoDcUzXSSUQ&oe=6961859A",
        "width": "",
        "height": ""
      }
    ]
  }
]
```

---

## ✅ Best Practices

- Always **verify that URLs are publicly accessible**. Private videos will not be processed.
- If you encounter incomplete data, **rerun the actor**. This often resolves temporary network or access issues.
- Use the **Full size thumbnail** option if you need the highest quality image.
- Keep the list of URLs reasonable in size per run to avoid hitting rate limits.

---

## ⚠️ Possible Errors and How to Handle Them

| Error | Meaning | Solution |
| --- | --- | --- |
| No URLs provided | The input did not contain any `post_urls` or `reel_urls` | Add valid Facebook video or reel URLs. |
| URL not accessible | Video is private, removed, or blocked in your region | Verify URL accessibility or use public videos. |
| Error in format extraction | Video metadata could not be fully retrieved | Rerun the actor; check the URL. |
| Selected thumbnail empty | No matching thumbnail found | Try using "Full size" as resolution. |

---

## 💌 Contact Support

If you encounter issues or unexpected results, contact:

[alphascraper69@gmail.com](https://mail.google.com/mail/u/0/#inbox)

---

## 🌈 Summary

The **Facebook Video/Reel Scraper Actor** is an easy-to-use tool that:

- Processes multiple video and reel URLs at once.
- Extracts high-quality thumbnails and all available metadata.
- Provides human-readable video quality info.
- Handles errors gracefully and maintains logs for debugging.

With this actor, you can streamline video metadata collection for research, media projects, or marketing campaigns.

---

# Here my another actors:

## Youtube Iteams:

- [🎶 Youtube Audio Downloader (Video/Shorts)](https://console.apify.com/actors/lTUPL4gmLTDNXBeWw/source)
- [Youtube Video Downloader Advanced](https://console.apify.com/actors/XOpQsUkgGZLGSCJd0/source)
- [Youtube Video Downloader ( Soundless )](https://console.apify.com/actors/gFsczW1QplIquv9eL/source)
- [Youtube Video Downloader](https://console.apify.com/actors/9kZQcUlHZRKp1ilZA/source)
- [Youtube Video Details Scraper](https://console.apify.com/actors/On4VfiWjGnT79clm1/source)
- [Youtube Transcript Ninja (Subtitles)](https://console.apify.com/actors/eWrsJHhdeEbVHChpX/source)
- [Youtube Thumbnails Downloader & Scraper](https://console.apify.com/actors/YShot3wkL0HJdRkD0/source)
- [Youtube Tags or Hashtags Scraper](https://console.apify.com/actors/O1FU99ID2ccR5wcS8/source)
- [Youtube Tags Scraper](https://console.apify.com/actors/1wVokAhQLbbeeFVfR/source)
- [Youtube Shorts Scraper lite](https://console.apify.com/actors/bOyWDt1IbXZsadWRp/source)
- [Youtube Shorts Downloader Pro](https://console.apify.com/actors/bN1AjNRMops81rGkg/source)
- [Youtube Shorts Comments Scraper](https://console.apify.com/actors/ON1C4qgHaEQEhhEmI/source)
- [Youtube Community Posts Scraper](https://console.apify.com/actors/X38E51BParHFNaCw1/source)
- [Youtube Channel Id Scraper Pro](https://console.apify.com/actors/2uuIEovgGHcYjEKyN/source)
- [Youtube Video Transcript  Scraper ( Subtitles )](https://console.apify.com/actors/IEmSN6FkNn0tw10BA/source)
- [Youtube Video Comments Scraper](https://console.apify.com/actors/URh4zBT1aesfE8QKc/source)
- [Youtube Shorts Scraper  Pro](https://console.apify.com/actors/G4McyHJJzc2TbUSo6/source)
- [Youtube Shorts Scraper](https://console.apify.com/actors/XP0WgKweF1M83FnmR/source)
- [Youtube Channel Scraper](https://console.apify.com/actors/ufMZfwMgyHeaoDdAd/source)
- [YouTube Video Description Extractor](https://console.apify.com/actors/Xqae3CmxqT3HfHaJ5/source)
- [YouTube Hashtag Scraper](https://console.apify.com/actors/d4bYqQ0LWuczEgumx/source)
- [YouTube Description Scraper pro](https://console.apify.com/actors/OVymx0bku0C8gowB0/source)
- [YouTube Comments Scraper | Pay Per Result](https://console.apify.com/actors/ict6AecoJ85T4RthZ/source)
- [YouTube Channel ID Scraper](https://console.apify.com/actors/P9XlG8ylMGqfoelOg/source)

## Tiktok Iteams:

- [Tiktok Video Downloader](https://console.apify.com/actors/dlyQGIrqOracdqOeb/source)
- [Tiktok Video Details Scraper Pro](https://console.apify.com/actors/kZMMAHBehLOdG2FBb/source)
- [Tiktok Profile Scraper](https://console.apify.com/actors/C9mdCvPs7mDV8AYdd/source)
- [TikTok Video Scraper](https://console.apify.com/actors/7NjipRJbS73X9Io90/source)
- [TikTok Profile Videos Scraper](https://console.apify.com/actors/F6ar6Hu5STLp5mdAf/source)
- [TikTok Profile Scraper pro](https://console.apify.com/actors/3fmkMmoCBQ4SBIIAN/source)
- [TikTok Audio Downloader 🎵](https://console.apify.com/actors/jHipu7fQihSVhBE3x/source)

## Snapchat Iteams:

- [Snapchat Video Downloader (Spotlight )](https://console.apify.com/actors/yKz99HNmn4AgmhPOf/source)
- [Snapchat Video  Details Scraper (Spotlight)](https://console.apify.com/actors/fyV48EkRqcNoeq2kH/source)
- [Snapchat Followers Scraper](https://console.apify.com/actors/PxBiNYw0mgZOagGyD/source)
- [Snapchat Profile     Scraper](https://console.apify.com/actors/siCUsZdm6xmc3g7HF/source)
- [Snapchat Profile Scraper  Mini](https://console.apify.com/actors/qhkQO51Cv6iHJxdAs/source)

## Instagram Iteams:

- [Instagram video Downloader + Scraper](https://console.apify.com/actors/zIpixF6ZjlbelQDrY/source)
- [Instagram Video Downloader (Soundlss)](https://console.apify.com/actors/QQkJuhIQp4pexakls/source)
- [Instagram Thumbnail Scraper Video & Reels](https://console.apify.com/actors/z8JOosBY8hlqiUthl/source)
- [Instagram Reels  Downloader](https://console.apify.com/actors/VRbovYCWXTZXuVaN2/source)
- [Instagram Profile URL to Username Converter & Extractor](https://console.apify.com/actors/FOApkedA1VuG6ncno/source)
- [Instagram Profile Scraper](https://console.apify.com/actors/5dvorBkg7ccX95wAg/source)
- [Instagram Post Videos Downloader](https://console.apify.com/actors/h95ZexZ0ifOX4JEYQ/source)
- [Instagram Followers Scraper](https://console.apify.com/actors/c55pdH9mCE02sj7Dg/source)
- [Instagram Audio Downloader](https://console.apify.com/actors/MQRNuEHUqKreEi8gI/source)
- [Instagram Video Scraper + Downloader](https://console.apify.com/actors/63Z5eSy3IxgdIEYOX/source)
- [Instagram Video  scraper Advanced](https://console.apify.com/actors/79ng2nukXLzUn0aWg/source)
- [Instagram Video Details  scraper](https://console.apify.com/actors/VLyBXSwQpHTFwUcds/source)
- [Instagram Reels Details scraper](https://console.apify.com/actors/oGR3xfeXTuIirhdlZ/source)
- [Instagram Followers Scraper Pro](https://console.apify.com/actors/MqW3EtUZXm6OHdvcI/source)

## Facebook Iteams:

- [Facebook reels Downloader  (Separate audio or video)](https://console.apify.com/actors/nuvIRaMeRIzz3cfxK/source)
- [Facebook Video Downloader advanced](https://console.apify.com/actors/2SU8ZuABbAVFNKMZa/source)
- [Facebook Video Details Scraper Advanced](https://console.apify.com/actors/umYouAXm92472jIdY/source)
- [Facebook Video Details Scraper](https://console.apify.com/actors/cQi4k63arffL6Cn0m/source)
- [Facebook Transcript & Subtitle scraper](https://console.apify.com/actors/hMNe1QYDOtcTc95qI/source)
- [Facebook Thumbnail Downloader Video & Reels](https://console.apify.com/actors/9SmYiqGTUia29Yd1Y/source)
- [Facebook Reels Downloader Advanced](https://console.apify.com/actors/3Zdnp9TnvltdoC44T/source)
- [Facebook Reels Details Scraper  Best and  Affordable](https://console.apify.com/actors/nuzr418MKJltywrCh/source)
- [Facebook Reels Details Scraper](https://console.apify.com/actors/OGBA89e5Ki6Y5amko/source)
- [Facebook Page Details Scraper](https://console.apify.com/actors/PL9nP9BrKDSsKwSZF/source)
- [Facebook Audio Downloader](https://console.apify.com/actors/uVrcf4OJ9VW8iCybQ/source)

## Amazon Iteams:

- [Amazon Search Scraper](https://console.apify.com/actors/YcgJR1WP1cHJhHzvH/source)
- [Amazon Product Details Scraper](https://console.apify.com/actors/1twpltijc10KFaVeb/source)
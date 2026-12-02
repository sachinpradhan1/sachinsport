# 🎬 Video Files Directory & Sequence Guide

This guide lists **every video** in your portfolio, its exact location in the website, its file path, orientation, and how you can replace any video anytime.

---

## 📍 Where Your Videos Are Stored on Disk
All video files are located in:
```
public/videos/
```
Thumbnails (for video covers) are located in:
```
public/videos/thumbnails/
```

---

## 🎡 Section 1: The 3D Rotating Wheel (`#work`)
These are the **6 featured highlight videos** displayed in the rotating 3D wheel stage.

| Position | Title on Wheel | Video File Name | Orientation | Disk Path |
| :---: | :--- | :--- | :---: | :--- |
| **01** | IELTS Speaking Mistake | `newhg1.mp4` | 16:9 Landscape | `/public/videos/newhg1.mp4` |
| **02** | Stage Persona & Energy | `newhg2.mp4` | 9:16 Vertical Reel | `/public/videos/newhg2.mp4` |
| **03** | Viral Script & Hook | `newhg3.mp4` | 9:16 Vertical Reel | `/public/videos/newhg3.mp4` |
| **04** | On-Camera Storytelling | `snapsave-app_3810606362347264465.mp4` | 9:16 Vertical Reel | `/public/videos/snapsave-app_3810606362347264465.mp4` |
| **05** | Audience Engagement | `snapsave-app_3809865079530437731.mp4` | 9:16 Vertical Reel | `/public/videos/snapsave-app_3809865079530437731.mp4` |
| **06** | Brand Voice & Connection | `snapsave-app_3812059778290782180.mp4` | 9:16 Vertical Reel | `/public/videos/snapsave-app_3812059778290782180.mp4` |

---

## 📱 Section 2: More Content Grid (`#more`)
These are the **11 videos** displayed in the "More Content" video grid below the wheel.

| Position | Video File Name | Type / Description | Disk Path |
| :---: | :--- | :--- | :--- |
| **01** | `snapsave-app_3835978020658097574.mp4` | Vertical Reel | `/public/videos/snapsave-app_3835978020658097574.mp4` |
| **02** | `WhatsApp Video 2026-04-10 at 2.42.49 PM.mp4` | Vertical Story / Clip | `/public/videos/WhatsApp Video 2026-04-10 at 2.42.49 PM.mp4` |
| **03** | `snapsave-app_3823656695277807906.mp4` | Vertical Reel | `/public/videos/snapsave-app_3823656695277807906.mp4` |
| **04** | `snapsave-app_3830180160285694750.mp4` | Vertical Reel | `/public/videos/snapsave-app_3830180160285694750.mp4` |
| **05** | `snapsave-app_3857820818026519614.mp4` | Vertical Reel | `/public/videos/snapsave-app_3857820818026519614.mp4` |
| **06** | `snapsave-app_3824380975166730668.mp4` | Vertical Reel | `/public/videos/snapsave-app_3824380975166730668.mp4` |
| **07** | `snapsave-app_3836702895106897839.mp4` | Vertical Reel | `/public/videos/snapsave-app_3836702895106897839.mp4` |
| **08** | `snapsave-app_3837440263724407025.mp4` | Vertical Reel | `/public/videos/snapsave-app_3837440263724407025.mp4` |
| **09** | `VID-20260317-WA0005.mp4` | Vertical Video | `/public/videos/VID-20260317-WA0005.mp4` |
| **10** | `WhatsApp Video 2026-04-10 at 2.39.56 PM.mp4` | Vertical Video | `/public/videos/WhatsApp Video 2026-04-10 at 2.39.56 PM.mp4` |
| **11** | `AQOTUW48lcCR2Ym3rB9wUIBMKO4DsvZwr2T8HYmGAGB44LQkSH08AFAZRA3-1Nr1bKfW1arK35jiAMXXFdyGHm_8j2tONAg8Dy0OkyQ.mp4` | Highlight Clip | `/public/videos/AQOTUW48lcCR2Ym3rB9wUIBMKO4DsvZwr2T8HYmGAGB44LQkSH08AFAZRA3-1Nr1bKfW1arK35jiAMXXFdyGHm_8j2tONAg8Dy0OkyQ.mp4` |

---

## ⚡ How to Replace Any Video

### Method 1: Drop & Overwrite (Zero Code Change)
1. Rename your new video file to match the exact name of the video you want to replace (for example: `newhg1.mp4`).
2. Copy it into `public/videos/` to overwrite the old file.
3. Your new video will immediately appear on the site!

### Method 2: Change Video in Code (`app/content.ts`)
1. Add your new video file with any name into `public/videos/` (e.g. `public/videos/my-new-reel.mp4`).
2. Open [`app/content.ts`](file:///c:/portpholio/app/content.ts).
3. Under `featuredWorks` (for the wheel) or `videos` (for More Content), update the filename:
   ```ts
   {
     title: "My New Speaking Reel",
     video: "/videos/my-new-reel.mp4",
     image: "/videos/thumbnails/my-new-reel.jpg",
     href: "#work",
   }
   ```
4. Save the file.

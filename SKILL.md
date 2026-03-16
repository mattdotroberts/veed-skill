---
name: veed-fabric
description: Generate talking head videos from a photo using VEED Fabric 1.0. Triggers on mentions of "veed", "fabric", or "talking video". Turns a headshot + audio file or text script into a lip-synced MP4 video via the fal.ai API.
---

# VEED Fabric — Talking Video Generator

Create realistic talking head videos from a single photo. Built for founders and non-video-makers who need professional video content without video editing skills.

## When to Use

Activate this skill when the user mentions:
- "veed" or "fabric" (the product/model name)
- "talking video" or "talking head video"
- "lip sync" or "lipsync" with a photo
- "animate my photo" to speak

Do NOT activate on generic video requests like "make a video" or "create content" unless they specifically mention VEED or Fabric.

## Prerequisites

The user must have a `FAL_KEY` environment variable set. If it is not set, tell the user:

```
FAL_KEY environment variable not found.

1. Get your API key at https://fal.ai/dashboard/keys
2. Set it: export FAL_KEY=your_key_here
```

Then stop — do not proceed without a valid key.

## Two Input Paths

### Path 1: Image + Audio (Lip-Sync)

The user provides:
- An **image** (headshot/photo with a visible face) — local file path or URL
- An **audio** file — local file path or URL

Supported formats:
- Image: JPG, JPEG, PNG, WebP, GIF, AVIF
- Audio: MP3, OGG, WAV, M4A, AAC

### Path 2: Image + Text (Text-to-Video)

The user provides:
- An **image** — local file path or URL
- A **text script** (1–2000 characters)

If the script exceeds 2000 characters, reject it immediately:
> Your script is {length} characters ({length - 2000} over the 2000-character limit, roughly 30–45 seconds of speech). Please shorten it or split into multiple videos.

## Step-by-Step Flow

### Step 1: Gather Inputs

Ask the user for the inputs you don't already have. At minimum you need:
- An image (path or URL)
- Either an audio file OR a text script

### Step 2: Voice Style (Text path only)

If using the text path, ask the user to pick a voice style:

| Preset | Description |
|---|---|
| Professional | Clear, confident, business tone |
| Casual | Warm, friendly, conversational |
| Energetic | Upbeat, enthusiastic, high-energy |
| Custom | User describes the voice in their own words |

Map the chosen preset to the `voice_description` API parameter. If the user picks "Custom", use their exact text.

### Step 3: Options

Ask the user about:

**Resolution** (default: 480p):
- 480p — $0.08/sec (standard) or $0.10/sec (fast)
- 720p — $0.15/sec (standard) or $0.20/sec (fast)

**Speed** (default: standard):
- Standard — normal generation speed
- Fast — faster but ~25% more expensive

### Step 4: Upload Local Files

If any input is a local file path (not a URL), upload it to fal.ai CDN:

```bash
# Step 1: Initiate upload — get presigned URL
UPLOAD_RESPONSE=$(curl -s -X POST "https://rest.fal.ai/storage/upload/initiate?storage_type=fal-cdn-v3" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"content_type\": \"$(file --mime-type -b LOCAL_FILE_PATH)\", \"file_name\": \"$(basename LOCAL_FILE_PATH)\"}")

# Extract URLs from response
FILE_URL=$(echo "$UPLOAD_RESPONSE" | jq -r '.file_url')
UPLOAD_URL=$(echo "$UPLOAD_RESPONSE" | jq -r '.upload_url')

# Step 2: Upload the actual file to the presigned URL
curl -s -X PUT "$UPLOAD_URL" \
  -H "Content-Type: $(file --mime-type -b LOCAL_FILE_PATH)" \
  --data-binary @LOCAL_FILE_PATH

# FILE_URL is now the publicly accessible CDN URL to use in API calls
```

Replace `LOCAL_FILE_PATH` with the actual path. Do this for each local file (image and/or audio).

### Step 5: Submit to Queue

Determine the endpoint based on user choices:

| Path | Speed | Endpoint |
|---|---|---|
| Image + Audio | Standard | `https://queue.fal.run/veed/fabric-1.0` |
| Image + Audio | Fast | `https://queue.fal.run/veed/fabric-1.0/fast` |
| Image + Text | Standard | `https://queue.fal.run/veed/fabric-1.0/text` |
| Image + Text | Fast | `https://queue.fal.run/veed/fabric-1.0/text/fast` |

**For Image + Audio:**
```bash
RESPONSE=$(curl -s -X POST "ENDPOINT_URL" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "image_url": "IMAGE_URL_HERE",
    "audio_url": "AUDIO_URL_HERE",
    "resolution": "480p"
  }')
```

**For Image + Text:**
```bash
RESPONSE=$(curl -s -X POST "ENDPOINT_URL" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "image_url": "IMAGE_URL_HERE",
    "text": "SCRIPT_TEXT_HERE",
    "resolution": "480p",
    "voice_description": "VOICE_DESCRIPTION_HERE"
  }')
```

Extract the request ID:
```bash
REQUEST_ID=$(echo "$RESPONSE" | jq -r '.request_id')
STATUS_URL=$(echo "$RESPONSE" | jq -r '.status_url')
RESPONSE_URL=$(echo "$RESPONSE" | jq -r '.response_url')
```

### Step 6: Poll for Status

Poll the status endpoint and report progress to the user:

```bash
STATUS=$(curl -s -H "Authorization: Key $FAL_KEY" "$STATUS_URL?logs=1")
```

Check the `status` field:
- `IN_QUEUE` — tell user: "In queue, position {queue_position}..."
- `IN_PROGRESS` — tell user: "Generating video..."
- `COMPLETED` — proceed to download

Poll every 5 seconds. If no completion after 5 minutes, tell the user and provide the request ID so they can check later.

### Step 7: Download Result

Once complete, fetch the result:
```bash
RESULT=$(curl -s -H "Authorization: Key $FAL_KEY" "$RESPONSE_URL")
VIDEO_URL=$(echo "$RESULT" | jq -r '.video.url')
```

Create output directory and download:
```bash
mkdir -p ./output
FILENAME="fabric-video-$(date +%Y-%m-%d-%H%M%S).mp4"
curl -s -o "./output/$FILENAME" "$VIDEO_URL"
```

### Step 8: Report to User

Tell the user:
- Local file saved: `./output/{filename}`
- Hosted URL: `{video_url}` (available temporarily on fal.ai CDN)
- File size from the API response

## Error Handling

| Error | Action |
|---|---|
| `FAL_KEY` not set | Show setup instructions (see Prerequisites) |
| Unsupported image format | List supported formats: JPG, JPEG, PNG, WebP, GIF, AVIF |
| Unsupported audio format | List supported formats: MP3, OGG, WAV, M4A, AAC |
| Text > 2000 chars | Show char count and overage, ask to shorten |
| Empty text | Ask user to provide a script |
| Local file not found | "File not found: {path}. Please check the path and try again." |
| Upload fails | "Failed to upload {filename}. Check your FAL_KEY and internet connection." |
| API error response | Show the error message from fal.ai |
| Generation timeout (>5 min) | Inform user, provide request ID for manual checking |
| Download fails | Show the hosted URL so user can download manually |

## Important Notes

- Always validate the `FAL_KEY` exists before making any API calls
- Always check file extensions against supported formats before uploading
- The text endpoint has a hard 2000-character limit — validate before submitting
- Default to 480p resolution and standard speed unless the user asks otherwise
- Create the `./output/` directory if it doesn't exist
- Use `jq` for JSON parsing — it should be available on most systems

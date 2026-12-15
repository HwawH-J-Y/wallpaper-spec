---
name: wallpaper-spec
description: Create or review multi-device wallpapers and three matching showcase images. Enforce delivery dimensions, native-resolution provenance, aspect-preserving high-quality upscaling, visual quality acceptance, and showcase layouts without imposing an artistic style.
metadata:
  version: "3.2"
---

# Wallpaper Spec v3.2

Chinese translation: [SKILL.zh-CN.md](SKILL.zh-CN.md). Both versions define the same requirements; use the language appropriate to the user.

## Scope

Govern dimensions, device adaptation, image quality, and showcase composition only. The user chooses subject, palette, brushwork, lighting, depth of field, and artistic style. Do not make the reference garden, pink clock, or branding mandatory. Honor requests for a subset; a complete set contains eight images: five device wallpapers and three showcases. Do not include avatars or an AVATAR showcase.

Retain the cover, PHONE, and MAC/IPAD layouts documented in the v2 conversation, with mandatory quality requirements. The original v2 SKILL.md/ZIP was unavailable; do not claim verbatim preservation of unread content.

## 1. Final delivery dimensions

All dimensions are width × height in pixels. Use the default HD column unless the user explicitly chooses the minimum compatibility tier. Never silently downgrade because a tool is limited. These are product delivery specifications, not the native screen resolutions of particular devices.

| Use | Aspect ratio | Minimum delivery | Default HD delivery | Count |
| --- | --- | --- | --- | --- |
| iPhone | Approximately 9:19.5 | 1290 × 2796 | 1440 × 3120 | 1 |
| iPad portrait | Approximately 3:4 | 2048 × 2732 | 3072 × 4096 | 1 |
| iPad landscape | Approximately 4:3 | 2732 × 2048 | 4096 × 3072 | 1 |
| Desktop / Mac | 16:9 | 2560 × 1440 | 3840 × 2160 | 1 |
| Apple Watch | 205:251, approximately 4:5 | 410 × 502 | 820 × 1004 | 1 |
| Social showcase | 3:4 | 1080 × 1440 | 1440 × 1920 | 3 |

Exact pixel dimensions take precedence over approximate ratios. Never stretch to fit a rounded ratio. Adapt to user-specified devices or dimensions and record the override. Changing DPI/PPI metadata does not add image detail.

## 2. Native generation resolution: traceability required

- Check the current tool's capabilities and use its highest available native output specification suitable for the target aspect ratio. Writing “4K/8K” in a prompt does not prove native output resolution.
- Preserve the original returned file and inspect its actual dimensions. Record requested settings, returned file dimensions, and any native-generation information disclosed by the tool separately. If internal generation resolution is undisclosed, record “internal native resolution unknown”; returned dimensions alone do not establish it.
- Record known built-in super-resolution rather than labeling that output native. If an input's source or processing history is unknown, say so; do not assume it was never enlarged.
- Never use chat thumbnails, screenshots, compressed social-media images, or mockup screenshots as production wallpaper masters. Reference screenshots are for layout only.
- Inspect source completeness and obvious defects first. Enlargement cannot correct broken structures, poor composition, or severe unintended defocus. Repair or regenerate first.
- Check portrait and landscape compositions separately. Never stretch a narrow portrait image into landscape. If cropping removes essential subjects, regenerate at a suitable ratio or outpaint, then inspect the result again.

## 3. Aspect-preserving high-quality upscaling and adaptation

1. Establish target dimensions and the effective source crop for each output. Preserve the master. Scale uniformly and then crop, or crop to the target ratio before uniform scaling. Never scale horizontal and vertical axes independently.
2. For cover scaling, use `s = max(target_width/source_width, target_height/source_height)`, then crop overflow around the center or subject. Record the crop. Rounded corners and device masks belong only in showcases, not wallpaper originals.
3. When effective native pixels are insufficient, prefer a reliable high-quality super-resolution tool. Record tool/model, settings, input/output dimensions, and total linear enlargement. If the model supports fixed factors only, upscale and then downsample with high-quality resampling to exact delivery dimensions.
4. If super-resolution is unavailable, high-quality resampling such as Lanczos may be attempted, but label it “resampling enlargement.” It does not recover missing real detail; matching pixel dimensions alone cannot pass acceptance. Do not use nearest-neighbor enlargement, repeated interpolation, or aggressive sharpening to fabricate detail.
5. Calculate enlargement against the effective source region used for the target composition, not the uncropped master. Record both super-resolution factor and final net enlargement. Do not confuse area multiplication with linear scaling. Avoid repeated generative upscaling that changes content.
6. No enlargement factor guarantees acceptable quality. If the result fails, repair, regenerate, or obtain a better source; do not keep enlarging merely to reach dimensions.
7. Preserve content and artistic intent. Do not invent textures, alter subject structure, rewrite text, or harden soft brushwork. Judge intentional soft focus, depth of field, haze, and pixel art against the user's intent rather than removing them as defects.

Check potential overlays from lock-screen clock/date, status bar, notch/camera cutout, bottom controls, and desktop icons. Avoid clipping or obscuring essential subjects. Safe areas vary with device and interface; do not invent universal exact margins. Without a specified model, use a reasonable illustrative overlay and identify the adaptation as generic. Never burn clocks, system UI, or mockup frames into wallpaper originals.

## 4. Mandatory quality acceptance

Inspect the actual exported files, not only thumbnails. Report dimension validation and visual validation separately. Both must pass before marking an output accepted.

### File validation

- Decode and read actual width and height; verify the selected delivery specification. Extensions, filenames, prompts, and DPI tags are not evidence of pixel dimensions.
- Prefer PNG. For JPEG, use quality at least 95 on a 0–100 encoder scale or a documented equivalent, and inspect compression damage. Avoid repeated lossy saves. PNG cannot restore an already damaged source.
- Convert to sRGB and embed the corresponding profile; do not merely relabel another color space as sRGB. Ensure files open correctly. Wallpaper outputs are fully opaque by default, without accidental transparent holes or blank borders.

### Visual validation

- Inspect at 100%: one image pixel per display pixel. If unavailable, inspect unscaled native-size crops and describe the method. A 200% view can help diagnose artifacts but cannot replace 100% acceptance.
- For each original, inspect at least three representative regions: the main subject, fine texture/high-contrast edges, and smooth gradients. Substitute relevant risk regions when a category is absent. Do not invent detail in flat-color, minimal, or intentionally soft work.
- Reject obvious unintended pixelation, aliasing, smearing, defocus, ghosting, compression blocks, banding, or abnormal colors.
- Reject obvious oversharpening, bright fringes/halos, repeated or fabricated textures, and structures incorrectly introduced by super-resolution. Compare source and result at comparable fields of view to check content and style consistency.
- Also inspect whole-image composition and simulated device display for crop, overlays, borders, and subject placement. For showcases, inspect text, icons, masks, device proportions, and foreground/background clarity.
- File size, a single sharpness score, and labels such as “Retina/4K” cannot substitute for visual acceptance.

### Failure handling

Repair or replace the source and recheck affected outputs. If tools, real source files, or 100% inspection are unavailable, explicitly mark the result “not inspected / failed” with a reason. Deliver it only as a preview or pending file, never as completed HD delivery. Do not substitute minimum dimensions without the user's explicit choice.

## 5. Three showcases

Keep this order. All three posters are portrait 3:4, composed directly at 1440 × 1920 by default. Do not enlarge a finished low-resolution poster. Only the internal screen in image 3 is landscape; the poster remains portrait.

| No. | Type | Required structure |
| --- | --- | --- |
| 1 | Full-screen lock-screen cover | Edge-to-edge wallpaper with oversized slender clock, date, and status bar; no phone frame or external blurred background |
| 2 | PHONE | Centered portrait phone mockup; top black pill with white serif PHONE label; clock, date, status bar, and bottom shortcuts/home indicator inside the screen |
| 3 | MAC/IPAD | Centered landscape-screen mockup within a portrait poster; matching MAC/IPAD label; landscape wallpaper with corresponding lock-screen treatment inside |

Default widths: phone mockup approximately 43% of canvas width; landscape mockup approximately 83%. Adjust reasonably for composition. Adapt the oversized slender clock's color to the wallpaper; pink is not mandatory. Use editable, controlled text layers for dates and clocks, not generated lettering. Add attribution only when the user supplies a brand name. Never copy reference branding or watermarks.

### Mandatory Gaussian-blurred backgrounds for images 2 and 3

- Use the corresponding wallpaper from the current series: phone version for image 2, landscape version for image 3.
- Duplicate it into a separate background layer, cover the canvas with uniform scaling, and apply Gaussian blur. Preserve its color atmosphere; a subtle light/dark overlay is allowed when needed.
- Default blur radius is 45–70 px at 1080 px canvas width, approximately 60–93 px at 1440 px width. Scale with canvas width. Record the tool's radius/sigma convention and adjust visually across implementations.
- Extend or mirror edges before blur to prevent transparent/black fringes. Never replace the outer background with white, light gray, a solid color, or paper texture.
- Blur the background layer only. Keep mockup screens, labels, and UI text clear. Never blur the fully composited poster.
- Do not add this external background blur to image 1. Intentional depth of field or soft focus within the artwork remains allowed.

Prefer programmatic or design-tool composition using accepted wallpaper files directly. Do not regenerate complete showcases with AI in ways that change the wallpaper. Fit internal images to visible screens with uniform scaling and cropping, never stretching. Follow the current tools' image-editing restrictions.

### Reference boundaries

Inspect these bundled screenshots for layout:

- [Image 1: Cover](references/01-cover.webp)
- [Image 2: PHONE](references/02-phone.webp)
- [Image 3: MAC/IPAD](references/03-mac-ipad.webp)

The original screenshots retain top/bottom black bars and viewer controls: ignore them and never reproduce them. The Gaussian-background rule overrides their white/light-gray outer backgrounds. Their particular artwork and branding are not mandatory. They are not high-resolution wallpaper masters.

## 6. Delivery and quality record

Deliver five device wallpapers and three showcases separately: eight images total. Use separate names or folders for originals and showcases; a mockup with a clock is not a usable wallpaper original.

Include a concise quality record in addition to the eight images, listing for each file:

| Field | Required information |
| --- | --- |
| File / purpose | Target device or showcase number |
| Source | Source file, tool, requested settings; explicitly identify unknown provenance |
| Native information | Disclosed native dimensions or “unknown,” plus actual returned file dimensions |
| Processing | Crop, effective source dimensions, resampling/super-resolution tool and settings, enlargement factors; state when no enlargement occurred |
| Final output | Measured dimensions, format, color space, and JPEG quality when applicable |
| Acceptance | Dimension check, 100% visual check, device adaptation check, defects and repair status |

For showcases, also record foreground/background source files and blur settings, confirming that only images 2–3 have blurred outer backgrounds. Use “unknown/not checked” rather than invented pass results.

The following quality prompt may be appended, but does not replace actual tool settings, dimension checks, or visual acceptance:

> Maximum available native resolution, clean details consistent with the intended artistic style, smooth gradients, no unintended blur, pixelation, compression artifacts, aliasing, excessive sharpening or upscaling halos. Preserve intentional soft focus, depth of field and painterly textures.

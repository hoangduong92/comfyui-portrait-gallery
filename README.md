# comfyui-portrait-gallery

**English** · [README.en.md](README.en.md)

Supports both the legacy canvas and **Nodes 2.0** (tested with ComfyUI frontend 1.57.4), including image browsing, previews, the dice and locking. After updating, hard-refresh the page (Ctrl+Shift+R) to load the new frontend scripts.

A local ComfyUI portrait reference gallery node that provides the same warm gallery display as `ai-portrait-gallery-zh`. It contains **1,499 PNG originals and 1,499 WebP thumbnails**: 893 front-face portraits and 606 styling references. It supports type and hair-length filters, 50 styles, Chinese, Japanese and ID search, favorites, and large-image previews.

![Search and select a portrait inside ComfyUI](docs/gallery-selection.png)



## Random on every run: a separate node

Add **image → Portrait Gallery → Random Portrait Gallery** and connect `image` to the next step of your workflow or to Preview Image. While unlocked, each execution draws a new original image. `origin` can be `all`, `builtin` or `user`. The default pool includes front-face portraits, styling references and custom portraits; different entries are not assumed to show the same person.

The original **PortraitGallery** keeps its required inputs and its first 6 outputs, adds an optional `language` input, and appends a `portrait` name output at the end. The random node uses the same 7 outputs. All data refers to the same image that was actually drawn; after execution the node shows the number and a preview. In both nodes, `language` controls the interface, details, descriptions and the `portrait` name output together; English mode uses the English metadata that is already included.

Click **🎲 Random** to draw and preview a portrait using the node's source and portrait-type filters, without running the workflow. When there are several candidates, the current image is avoided. Turn on **🔒 Lock random** and the dice is disabled; later runs keep using the image for the current `portrait_id` and all of its outputs. The lock state and number are saved with the workflow. Click the dice or run once before locking. After locking, changing the filters does not change the current image; if the original is missing or was cleaned up, a clear error is raised instead of drawing another image automatically.

After unlocking, each run draws randomly again, so a run may repeat a choice by chance. An unlocked manual preview does not fix the selection of the next run. Missing or cleaned-up originals are excluded from the random pool; if no usable image is available, a clear error is raised. The node does not start or add workflow tasks on its own.


Import [the random portrait preview example](example_workflows/random_portrait_preview.json); a matching `.api.json` workflow is included.

The random pose node also accepts optional `pose_system` (system) and `angle` (viewing angle) filters; the random portrait node accepts a `section` filter (`face` / `styling` / `custom`). These filters default to `all`, so existing random workflows behave as before.

![Standalone random portrait node, tested](docs/random-node.png)


## Upload one custom portrait

1. Click **Upload portrait** at the top of the standalone gallery or of the gallery embedded in a node.
2. Choose one ready reference image, check the preview and enter a name. The name in the other language is optional; if it is left empty, the existing name is used and nothing is translated automatically. The **中文 / English** switch at the top changes the whole gallery page, filters, details, help and upload controls, and also the node's text output language. After switching, run the workflow again to update the outputs.
3. Click **Save to gallery**. On success the view switches to the "Custom" source, clears the category, search and other filters, and opens the large view of the new asset.
4. In the large view, click **Use this portrait → ComfyUI** to write it back to the current node. Uploading and selecting never run or queue the workflow automatically.

The reference type can be set to uncategorized, front face or styling; hair length is optional and defaults to uncategorized. Source portrait IDs, original Japanese descriptions and identity pairings are not invented.

Only static PNG, JPEG and WebP files are supported, one at a time, limited to **20 MiB and 32 million pixels**. The server checks the actual content and rejects animations, damaged images and out-of-bounds paths. The full image is converted to PNG, keeping its size and transparency. A WebP preview within 800×1000 and a WebP thumbnail within 400×500 are generated. Transparent areas of the node's IMAGE output are composited onto white. Upload only imports the image: it does **not automatically extract, cut out, remove the background or modify the person**. Custom upload does not yet support batch import, editing or deletion; built-in assets can be deleted or replaced through the edit function.

Custom data is saved in **`ComfyUI/user/portrait_gallery/`**, separate from the node code and the built-in assets, so updating the code does not overwrite it:

- `data/custom.json`: stable `u-` + UUID IDs, Chinese and English names, category, original file name, dimensions, upload time and checksum.
- img/full/ (PNG), img/preview/ (WebP), img/thumb/ (WebP): the full image, the preview and the thumbnail, matched by the same ID.
- Back up this user directory separately. The clients of the local ComfyUI service share this library; there is no account or multi-user permission isolation.
- `COMFYUI_PORTRAIT_GALLERY_USER_LIBRARY` can point to another persistent, writable directory that is visible inside the container.

New **All sources / Built-in / Custom** filters and separate counts were added. Without the built-in index, custom assets can still be uploaded and used. The `portrait_id` for custom assets is the new stable ID, and `source_id` metadata is empty so that no original site ID is reused. The existing 6 outputs, old IDs and wire connections stay compatible.

API: `POST /portrait_gallery/upload` takes multipart fields `image` and `name`, and optional `other_name`, `language` (zh/en), `section` (custom/face/styling) and `hair` (unknown/short/medium/medium-long/long). On success it returns 201 with `record`, and a `catalog` containing `records` and `meta`; on failure it returns an error code. The index is locked and replaced atomically, and a failed upload rolls back the new files. `GET /portrait_gallery/catalog` keeps its array format and adds `origin=builtin/user`; `GET /portrait_gallery/meta` provides counts and the missing-state. Image endpoints only read files registered in the index.

![Custom upload preview and name form](docs/custom-upload-form.png)

![Custom asset large view](docs/custom-upload-selected.png)


## Install and use

1. In the `ComfyUI/custom_nodes/` directory, run `git clone https://github.com/wangweihong/comfyui-portrait-gallery.git`, or copy the whole node folder into that directory and keep the `library/` asset library; then restart ComfyUI and refresh the browser. The repository includes all assets; the first clone downloads about 4.55 GiB of images. There is no need to upload or unpack a deployment ZIP.
2. Add the **image → Portrait Gallery → Portrait Gallery** node.
3. Click **Browse portrait gallery · front face / styling / hair / search**.
4. Browse or search, open a large image, and click **Use this portrait → ComfyUI**. The selection is written back to the current node only and does not run automatically.
5. The node shows the selected PNG original. Connect the `image` output to an image-reference workflow and run it manually.

`example_workflows/portrait_gallery_preview.json` is a ready-to-import preview and save flow for original images. Every example has a matching `.api.json` file with the same name.

Assets, metadata and pages are all read locally; there are no statistics and no runtime downloads. Portraits and styling references are separate collections from the original site and do not represent paired images of the same person. Records without a style description on the original site are not filled in with invented content.

## Output

| Output | Type | Content |
| --- | --- | --- |
| image | IMAGE | Full PNG original, RGB, transparent areas composited onto white, original size kept |
| width / height | INT | Output width and height |
| portrait_id | STRING | Selected portrait ID |
| description | STRING | Reference type, hair length and any style description from the original site, in the current language |
| section | STRING | Front-face reference / styling reference |

Advanced: the environment variable `COMFYUI_PORTRAIT_GALLERY_LIBRARY` can point to another complete library root. The server only allows images registered in the index, and rejects path traversal, unknown IDs and symbolic links that point outside the library.

## Qwen Image 2.1 · face and outfit swap with pose editing

The old workflows were replaced directly and renamed to match what they actually do. The MOSS name is no longer used.

| Workflow | Visual JSON | API JSON | Purpose |
| --- | --- | --- | --- |
| 01 Two-stage face and outfit swap with pose editing | [Import](example_workflows/01_QwenImage2.1_换脸换装与姿态编辑_两阶段.json) | [API](example_workflows/01_QwenImage2.1_换脸换装与姿态编辑_两阶段.api.json) | Stage 1 swaps face and outfit; stage 2 transfers the pose through PoseStudio V2 |
| 02 Three-image face and outfit swap | [Import](example_workflows/02_QwenImage2.1_换脸换装_三图参考.json) | [API](example_workflows/02_QwenImage2.1_换脸换装_三图参考.api.json) | Image 1 original person, image 2 costume, image 3 target portrait; one sampling pass |

01 requires the pose, portrait and costume galleries at the same time; 02 only needs the portrait and costume galleries. First copy the [bundled original person image](example_workflows/assets/h3_bfs_original_teal_character_20261014.png) to `ComfyUI/input/`, or choose your own reference image in Load Image. For the model paths, the role of each reference and the test scope, see the [full guide](example_workflows/qwen21_gallery_workflows.md).

01 keeps the stage 1 configuration that already worked. Stage 2 uses **image 1 pose gallery line art and image 2 the stage 1 decoded result**, and only the stage 2 model branch loads the QI2.1 PoseStudio V2 LoRA (strength 1). 25 steps, CFG 1, Euler/simple, fixed seed 2026103002. The full chain was tested: the stage 1 output has exactly the same RGB pixels as the result before the fix. The P003 rear-facing turn, looking back and hand-on-hip pose were followed. Other poses, fingers and back-side costume details still need checking.

![Stage 1 person and costume replacement](docs/images/qwen21_gallery/stage1.png)

![Stage 2 pose editing](docs/images/qwen21_gallery/stage2.png)

A new `portrait` STRING output has been added at the end; it returns the portrait name in the current language.

## Local assets and maintenance

`library/data/` holds the original and Chinese manifests, `library/img/full/` holds the PNG files, `library/img/thumb/` holds the WebP files, and `library/SOURCE.json` records the source. The original images and thumbnails total about 4.55 GiB. For a local install, prefer hard links to share existing assets rather than copying a deployment ZIP or `dist/`.

If the asset directory is missing, it can be restored from a project that has already been fully downloaded:

```bash
python3 scripts/install_library.py --source /absolute/path/to/ai-portrait-gallery-zh
```

Dependencies use the Pillow, NumPy, PyTorch and aiohttp that come with ComfyUI. There are no extra inference-model dependencies.

```bash
python3 -m unittest discover -s tests -v
node --check web/portrait_gallery.js
node --check web/app.mjs
```

Image and metadata source: [AI モデル顔データベース](https://ai-portrait-gallery.pages.dev/), original author [あぎ](https://x.com/agi_aibusi). See `THIRD_PARTY_NOTICES.md` for the full source and scope of use. The MIT license for the independent code does not change the terms that apply to third-party assets.

```bash
node --test tests/test_random_frontend.cjs
```

## Name output and language

Both the fixed and the random node support `language=zh/en`, and the language is saved with the workflow. A new 7th `portrait` output contains only the current asset name; the order of the first 6 ports is unchanged. Built-in portraits use the style names from the source; when there is no detailed name, the hair length and reference type are used, and no personal name is invented. Custom assets use the name the user entered for the matching language; custom text without a translation keeps its original text. The gallery's project link points to this repository.

## Delete and replace built-in assets

- Click **Edit** at the top of the gallery, tick cards directly, and click **Delete selected assets**. You can use the existing category and search filters, or select all current results. Each asset is handled on its own; assets are not grouped by name or source ID. Custom uploads are not part of built-in asset management.
- Below **Open in new window** in the large view, **Delete** and **Replace** are available directly. Delete removes the asset's image files and frees the space. Replace accepts static PNG/JPEG/WebP up to 20 MiB and 32 million pixels; it keeps the ID, category and other information, and updates the preview and thumbnail.
- **Manage built-in assets** at the top is only for global handling after an update, and does not require selecting images again. Decide separately whether previously deleted assets should still be deleted and whether previously replaced assets should keep using the replacement image, then click **Run**. After it runs, the counts of deleted, replaced, kept and failed assets are shown. Choosing to keep a built-in asset stops the matching follow-up action. If a file has not been restored yet, the operation reports a failure and keeps the record so it can be retried after the asset is updated.

Startup, browsing or updating never deletes or replaces anything automatically. Records are saved in `ComfyUI/user/portrait_gallery/data/builtin_changes.json`, and replacement source files are saved in `ComfyUI/user/portrait_gallery/replacements/<id>/<revision>/`. Both are saved together when you back up. Clients of the same service share this data. Replacement sources and older versions are kept. Deleting images from the working directory does not remove Git history objects.

A deleted ID shows a clear error in a fixed workflow and is skipped by the random node. A replacement keeps the original ID, and the node reads the new image. The interface only handles registered built-in assets and rejects symbolic links and out-of-bounds paths. After deployment, restart ComfyUI and refresh the page to enable the new interface. Until the interface loads, the new entry is hidden and existing browsing is not affected.

Developer API: `GET /portrait_gallery/manage/summary`; `POST /portrait_gallery/manage/plan` accepts `{ids, mode}` or `{choices: {deleted: "delete" / "keep", replaced: "replace" / "keep"}}`; `POST /portrait_gallery/manage/apply` accepts `{request, token}`; `POST /portrait_gallery/manage/replacement` accepts multipart `id` and `image`.

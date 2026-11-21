# Universal Media Player Wiki instructions

Before making changes, follow `C:\Users\Qlustrator\.copilot\instructions\homey-wiki.md` for Wiki guidance, `C:\Users\Qlustrator\.copilot\instructions\homey-develop.md` for development and Homey testing, and `C:\Users\Qlustrator\.copilot\instructions\homey-app.md` for relevant app conventions.

- Verify the current app source before changing documented behavior. Keep the distinction between browsing a media server and commanding a destination player.
- Duration is in milliseconds. Finish events use server metadata plus a delay; they are not speaker feedback.
- Keep the direct-output Advanced Flow example with Finish unchecked. Checking Finish delays output tags, so a downstream destination would start only after the wait.
- Retain the source-confirmed trigger-filter limitation until the implementation is fixed and validated. Do not present trigger-based screenshots as verified current operation.
- Preserve the eight active custom card pages and compact device/group navigation. Do not document inactive settings screens.
- Widgets are a top-level Wiki section, separate from Devices and App settings. Keep a Widgets index page and one subpage for each widget type.
- Use concise Wiki filenames that reflect their page title and hierarchy, such as `Widgets-Media-Player.md`. Update every link when renaming and leave a forwarding page at the old name to preserve its URL.
- Put image captions and explanatory text beneath images, not beside them. Keep the image on its own paragraph with a blank line before the text; place text beside an image only when it is small and all related text fits clearly.

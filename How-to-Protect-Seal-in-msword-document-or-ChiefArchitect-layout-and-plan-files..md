## Problem
How can I stop people form copying my seal I insert into my msword document or into ChiefArchitect layout and plan files.

## Solution
Protecting a professional seal (such as a PE, architectural, or land surveying stamp) from being stolen, lifted, or reused by others requires different strategies depending on whether you are working in **Microsoft Word** or **Chief Architect**.

Because digital files can technically be screenshotted or unpacked, the goal is to make it as legally binding and technically difficult as possible to extract or manipulate your seal.

---

### 1. In Microsoft Word Documents

Word documents are notoriously easy to extract images from (by changing the file extension from `.docx` to `.zip` and looking in the media folder). To prevent your seal from being lifted:

* **Convert to a Flattened PDF First:** Never distribute your final signed and sealed document as a `.docx` file. Always export or save the document as a **PDF** (`File > Save As > PDF`).
* **Apply Digital Signatures & Certificates:** Secure your PDF using a digital ID or certificate (via Adobe Acrobat or a signing service). A digital certificate locks the document content; if anyone tries to tamper with or extract elements like your seal, the digital signature will break, alerting third parties that the document has been compromised.
* **Flatten the Seal into the Background:** If you must share a Word document, insert your seal as a low-to-medium-resolution image (around 150 DPI) rather than a crisp vector, and place a transparent or semi-transparent shape/watermark directly over or partially overlapping it. This makes clean cropping or lifting difficult.

---

### 2. In Chief Architect Layout Plans

In Chief Architect, plan files and layout sheets are often shared with clients, contractors, or plan reviewers. To protect your seal from being copy-pasted out of your layout:

* **Export Layouts to Locked PDFs:** Just like with Word, never send native `.layout` or `.plan` files to clients or outside parties unless they are collaborators you explicitly trust. Always print or export your layout sheets to **PDF**.
* **Lock the PDF Security Settings:** When exporting to PDF from Chief Architect (or when processing the PDF in Adobe Acrobat Pro), apply security restrictions:
* **Disable Content Copying:** Turn on security settings that restrict "Content Copying for Accessibility" or text/image extraction. While a determined user can take a screenshot, this blocks basic right-click copying or vector extraction tools.
* **Password Protect Editing:** Set a password required to change permissions, preventing unauthorized users from editing the PDF layers or deleting elements.


* **Merge or Rasterize Layers on Export:** When exporting your layout sheets, ensure your export settings flatten the drawing layers. Exporting as a high-quality raster image format (like a flattened TIFF or high-res flattened PDF) merges the seal into the background pixels, preventing someone from selecting the seal independently and clicking "Save As Picture."
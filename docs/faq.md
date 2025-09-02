# FileExchange FAQ

**Q: What platforms are supported?**
A: Windows, macOS, Android, iOS (via .NET MAUI Blazor Hybrid)

**Q: What file types can I convert?**
A: PDF, DOCX, XLSX, CSV, JPG, PNG, and more. See the app UI for the full list.

**Q: How do I add support for a new file type?**
A: Implement a new converter service, register it in DI, and update the UI.

**Q: Where are files stored?**
A: Files are processed in memory or in a temporary directory and deleted after conversion.

**Q: Is there a file size limit?**
A: Yes, large files may be limited by platform or memory constraints. See app settings for details.

**Q: How do I report a bug?**
A: Open a GitHub Issue with details and steps to reproduce.

---

_For more, see `docs/overview.md` and `docs/setup.md`._

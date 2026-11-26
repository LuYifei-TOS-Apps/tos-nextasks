# NexTasks for TOS 7

NexTasks keeps tasks, lists and assignments in private or shared spaces. This TOS package uses the upstream 0.8.0 image on x86_64 and aarch64.

Open NexTasks from App Center or visit `http://NAS:19153` on a trusted network. Your first account becomes the operator. An authorized NAS administrator can read the generated setup code from `/data/.tos-setup-code` in Docker Manager. Enter it on the setup screen, choose your own password, and create a task in the initial private list. The operator can invite other users into shared spaces.

NexTasks runs as UID and GID 1000. Its main data mount is at `/data` in the container. The database, attachments, signing data, application logs and backups all live in that directory. Use the application's backup interface and protect backup files as you would the original data. Check the Docker Manager mount and the uninstall options when replacing the application.

Use an HTTPS reverse proxy for remote access. Configure the public URL and trusted proxies before using invitation links, external sign-in or the companion app through the proxy.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://github.com/DerKezorm/nextasks)

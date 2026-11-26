# Modern UI for OTOBO

Four agent skins for **OTOBO 11.1**. The layout stays the same. Header, links, and buttons take one accent. Each agent picks a color in personal preferences.

Licensed under the [GNU General Public License v3.0](LICENSE).

| Skin | Accent |
| --- | --- |
| Modern UI Blue | `#24548a` |
| Modern UI Green | `#2a6249` |
| Modern UI Gray | `#4e5666` |
| Modern UI Red | `#8a3d3d` |

Znuny is not covered yet.

## Install

**On your OTOBO.** [Softoft installs Modern UI](https://softoft.de/services/agent-skin) on OTOBO 11.1 (staging, then production). English page: [Modern UI for OTOBO](https://softoft.de/en/services/agent-skin). Prerequisite: OTOBO 11.1 and access to that instance.

**Switch color after install.** In the agent interface open the user menu, then **Personal preferences**, then **Skin**. Choose Modern UI Blue, Modern UI Green, Modern UI Gray, or Modern UI Red.

**Local lab.** From this repository:

```powershell
Copy-Item env.example .env
.\scripts\install.ps1
```

Open http://127.0.0.1:8111/otobo/index.pl and sign in as `root@localhost` / `root`. The script starts MariaDB and Elasticsearch, installs OTOBO 11.1.1, and selects the lab skin. A second run leaves an existing installation in place. `.\scripts\register-skin.ps1` selects skin `lab` again after the install.

## Screenshots

Modern UI Blue — dashboard and ticket:

![Modern UI Blue dashboard](docs/images/softoft-indigo-dashboard.png)

![Modern UI Blue ticket](docs/images/softoft-indigo-ticket-zoom.png)

Modern UI Green — statistics:

![Modern UI Green statistics](docs/images/softoft-teal-statistics.png)

Modern UI Gray — administration:

![Modern UI Gray administration](docs/images/softoft-amber-admin.png)

Modern UI Red — queue:

![Modern UI Red queue](docs/images/softoft-crimson-ticket-queue.png)

More screens are on the [service page](https://softoft.de/services/agent-skin).

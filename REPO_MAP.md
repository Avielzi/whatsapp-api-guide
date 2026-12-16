# מפת הריפו (REPO_MAP)

> קובץ שנוצר אוטומטית. לא עורכים ידנית. מריצים מחדש:
> `python3 .claude/repo-map/repo_map.py`
> הגרסה ל-Claude: [`repo-map.json`](./repo-map.json). הגלובוס האינטראקטיבי: [`repo-map.html`](./repo-map.html) (מורידים ופותחים בדפדפן).

**13 קבצים, 7 קשרים, 0 הפניות שבורות.**

## תרשים

חץ מלא: קישור Markdown. חץ מקווקו: אזכור נתיב בתוך `backticks`. חץ עבה: import בקוד. צבע לפי `status`: ירוק approved, צהוב experimental, כתום draft, אפור deprecated, לבן בלי סטטוס. החצים שיוצאים מ-`INDEX.md` ומ-`README.md` לא מצוירים כי הם מפנים כמעט לכל קובץ. הם מופיעים בטבלאות וב-JSON.

```mermaid
flowchart LR
  n__auto_update_json[".auto-update.json"]
  n__gitattributes[".gitattributes"]
  n_DASHBOARD_md["DASHBOARD.md"]
  n_LICENSE["LICENSE"]
  n_README_md["README.md"]
  n_SETUP_GUIDE_HE_md["SETUP_GUIDE_HE.md"]
  n_TRANSLATIONS_md["TRANSLATIONS.md"]
  subgraph n_dir__claude[".claude/"]
    n__claude_settings_json["settings.json"]
  end
  subgraph n_dir__github_scripts[".github/scripts/"]
    n__github_scripts_sync_meta_py["sync_meta.py"]
  end
  subgraph n_dir_whatsapp_integration["whatsapp_integration/"]
    n_whatsapp_integration_main_py["main.py"]
  end
  subgraph n_dir_whatsapp_integration_src_api["whatsapp_integration/src/api/"]
    n_whatsapp_integration_src_api_client_py["client.py"]
    n_whatsapp_integration_src_api_webhook_py["webhook.py"]
  end
  subgraph n_dir_whatsapp_integration_src_safety["whatsapp_integration/src/safety/"]
    n_whatsapp_integration_src_safety_opt_out_py["opt_out.py"]
  end
  n_DASHBOARD_md --> n_README_md
  n_SETUP_GUIDE_HE_md -.-> n_README_md
  n_whatsapp_integration_main_py ==> n_whatsapp_integration_src_api_client_py
  n_whatsapp_integration_main_py ==> n_whatsapp_integration_src_safety_opt_out_py
  n_whatsapp_integration_src_api_webhook_py ==> n_whatsapp_integration_src_safety_opt_out_py
```

## הקבצים המרכזיים

הקבצים שהכי הרבה קבצים אחרים מפנים אליהם.

| קובץ | נכנסים | יוצאים | סטטוס |
|---|---|---|---|
| [`README.md`](./README.md) | 2 | 2 | - |
| [`whatsapp_integration/src/safety/opt_out.py`](./whatsapp_integration/src/safety/opt_out.py) | 2 | 0 | - |
| [`LICENSE`](./LICENSE) | 1 | 0 | - |
| [`SETUP_GUIDE_HE.md`](./SETUP_GUIDE_HE.md) | 1 | 1 | - |
| [`whatsapp_integration/src/api/client.py`](./whatsapp_integration/src/api/client.py) | 1 | 0 | - |

## כל הקבצים

| קובץ | סוג | סטטוס | נכנסים | יוצאים | כותרת |
|---|---|---|---|---|---|
| [`.auto-update.json`](./.auto-update.json) | config | - | 0 | 0 |  |
| [`.claude/settings.json`](./.claude/settings.json) | config | - | 0 | 0 |  |
| [`.gitattributes`](./.gitattributes) | asset | - | 0 | 0 |  |
| [`.github/scripts/sync_meta.py`](./.github/scripts/sync_meta.py) | code | - | 0 | 0 |  |
| [`DASHBOARD.md`](./DASHBOARD.md) | doc | - | 0 | 1 | 📊 Repository Dashboard & Analytics |
| [`LICENSE`](./LICENSE) | asset | - | 1 | 0 |  |
| [`README.md`](./README.md) | doc | - | 2 | 2 | 🚀 WhatsApp API: The Ultimate Safety & Anti-Ban Guide |
| [`SETUP_GUIDE_HE.md`](./SETUP_GUIDE_HE.md) | doc | - | 1 | 1 | מדריך הגדרה: שדרוג WhatsApp API ואוטומציה ל-GitHub |
| [`TRANSLATIONS.md`](./TRANSLATIONS.md) | doc | - | 0 | 0 | תרגומים ותמיכה בשפות - Translations & Language Support |
| [`whatsapp_integration/main.py`](./whatsapp_integration/main.py) | code | - | 0 | 2 |  |
| [`whatsapp_integration/src/api/client.py`](./whatsapp_integration/src/api/client.py) | code | - | 1 | 0 |  |
| [`whatsapp_integration/src/api/webhook.py`](./whatsapp_integration/src/api/webhook.py) | code | - | 0 | 1 |  |
| [`whatsapp_integration/src/safety/opt_out.py`](./whatsapp_integration/src/safety/opt_out.py) | code | - | 2 | 0 |  |

## בריאות הריפו

### הפניות שבורות

אין.

### קבצים ששום קובץ לא מפנה אליהם

- `.github/scripts/sync_meta.py`
- `DASHBOARD.md`
- `TRANSLATIONS.md`
- `whatsapp_integration/main.py`
- `whatsapp_integration/src/api/webhook.py`

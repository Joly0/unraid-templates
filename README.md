# Unraid templates

My Docker templates and plugins for Unraid. You can install them from **Community Apps**: open the **Apps** tab on your server and search for the name.

## Docker containers

- [finscope](https://github.com/netz-sg/finscope)
- [gluetun-webui](https://github.com/Sir-Scuzza/gluetun-webui)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [netbird-sidecar](https://github.com/netbirdio/netbird)
- [NPMplus](https://github.com/ZoeyVid/NPMplus)
- [ollama](https://ollama.com/)
- [ontime](https://github.com/cpvalente/ontime)
- [open-webui](https://github.com/open-webui/open-webui)
- [WindowsinDocker](https://github.com/dockur/windows)
- [zerobyte-agent](https://zerobyte.app/)

Deprecated, no longer maintained here:

- [chatbot-ollama](https://github.com/ivanfioravanti/chatbot-ollama)
- [dokemon-agent](https://dokemon.dev/)
- [dokemon](https://dokemon.dev/)
- [lobe-chat](https://github.com/lobehub/lobe-chat)
- [Lodestone](https://github.com/Lodestone-Team/lodestone)
- [opencloud](https://opencloud.eu/)

## Plugins

- [Pangolin CLI](https://github.com/Joly0/unraid-pangolin_cli)
- [Pangolin Newt](https://github.com/Joly0/unraid-pangolin_newt)

## Help

- **The app itself has a problem:** ask in the project linked above.
- **The template is wrong or outdated:** open an [issue](https://github.com/Joly0/unraid-templates/issues) in this repository.

## Working on the templates

- `containers/`: one XML file per Docker container.
- `plugins/`: one XML file per plugin.
- `icons/`: icons used by the templates.
- `docs/xml-reference.md`: all XML options that Unraid supports. Generated, do not edit it by hand.
- `ca_profile.xml`: the profile shown in Community Apps.

This command updates the XML reference, and lists new and removed options and wrong categories in the templates:

```bash
python3 scripts/update-xml-reference.py
```

A GitHub Action runs it once a month and opens a pull request if Unraid changed something.

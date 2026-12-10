# Gas: letture contatore con conferma umana

Installazione: copia `packages/gas_letture.yaml` in `/config/packages/` (con `homeassistant: packages: !include_dir_named packages`),
incolla `dashboards/elettrodomestici_gas.yaml` come vista della dashboard Elettrodomestici,
sostituisci tutti i `TUO_...`, esegui *Verifica configurazione* e riavvia.

Se Claude non riesce a "scrivere" il contatore da Assist, le cause tipiche sono:
1. L'agente Anthropic ha "Controlla Home Assistant" disattivo (Impostazioni → Dispositivi → Anthropic → configura → API LLM = Assist).
2. Le entità/script non sono esposti ad Assist (Impostazioni → Assistenti vocali → Esponi). Esporre **solo** `script.gas_proponi_lettura`.
3. Assist non può impostare lo stato di un `sensor` né modificare file YAML: per questo il contatore è un `input_number` scritto da uno script.

Modifiche al codice HA: l'agente dentro HA non può scrivere file. Serve Claude Code sulla cartella `/config`
(add-on SSH / Samba / repo git); l'approvazione è il prompt dei permessi + `git diff` + "Verifica configurazione" prima del reload.

Storico: logbook, `sensor.gas_ultima_registrazione` (recorder), `sensor.gas_contatore` (statistiche permanenti, Energia),
`/config/gas_letture.csv`, log di sistema (`logger: gas_letture`).

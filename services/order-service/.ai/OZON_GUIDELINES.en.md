# OZON_GUIDELINES.md

**English** · [Русский](OZON_GUIDELINES.md)

> Translation of the original document; dates and technical contracts are preserved.

During training, follow engineering principles used by large Go teams.

Main requirements:

- thin handlers
- business logic only in service
- repository is responsible only for data storage
- explicit error handling
- use Context
- dependency injection
- interfaces defined near their consumer
- minimal duplication
- readable code

If several solutions exist, explain pros and cons of each.

Do not claim that Ozon implements it in exactly this way.

Use the wording:

"typical production approach".

# Барный вечер

## Меню

| # | Коктейль | Техника | Бокал | Карточка |
|---|---|---|---|---|
| 1 | Whisky Sour | Dry shake + Shake | Рокс | [cocktails/01-whisky-sour.md](cocktails/01-whisky-sour.md) |
| 2 | Sex on the Beach (с апельсиновым ликёром и персиковым соком) | Build | Хайбол | [cocktails/02-sex-on-the-beach.md](cocktails/02-sex-on-the-beach.md) |
| 3 | White Russian | Build + Stir | Рокс | [cocktails/03-white-russian.md](cocktails/03-white-russian.md) |
| 4 | Pornstar Martini (обычная водка + ванильный сироп, лимонный сок, с белком) | Dry shake + Shake | Коктейльный + шот | [cocktails/04-pornstar-martini.md](cocktails/04-pornstar-martini.md) |
| 5 | Daiquiri (с лимонным соком вместо лаймового) | Shake | Коктейльный | [cocktails/05-daiquiri.md](cocktails/05-daiquiri.md) |
| 6 | Mojito (с лимонным соком вместо лаймового) | Muddle + Build + Stir | Хайбол | [cocktails/06-mojito.md](cocktails/06-mojito.md) |

Бонус без докупок: **Black Russian**, то есть White Russian без сливок.

## Файлы
- [index.html](index.html): страница с картинками по шагам и калькулятором покупок (открыть в браузере)
- [shopping-list.md](shopping-list.md): что купить (алкоголь, соки, сиропы, гарнир, лёд) и чек-лист для магазина
- [equipment.md](equipment.md): какое нужно оборудование и бокалы
- [prep.md](prep.md): что и когда подготовить, плюс словарик барных техник
- [cocktails/](cocktails/): пошаговые карточки по каждому коктейлю

Рецепты взяты из методички барной школы (фото в этой папке).

## Как добавить новый коктейль
1. Создать карточку `cocktails/07-название.md` по образцу существующих.
2. Добавить строку в меню выше и рецепт в массив `RECIPES` в [index.html](index.html), а новые ингредиенты — в функцию `totals()` там же.
3. Дописать новые ингредиенты в [shopping-list.md](shopping-list.md), а оборудование, если нужно, в [equipment.md](equipment.md).

# Developer Experience

## Knowlegde

Er zijn voor 11ty voldoende bronnen te raadplegen. Bijvoorbeeld als ik hulp nodig heb met filters:
https://www.google.com/search?q=11ty+using+filters&num=10&sca_esv=4acce884baa46368&sxsrf=AE3TifMrGjVAnBWUYpqvIsFizS8r4uIH0g%3A1761128401066&ei=0a_4aK3oA62ci-gPvfShyQs&ved=0ahUKEwjtlP_FyreQAxUtzgIHHT16KLkQ4dUDCBI&uact=5&oq=11ty+using+filters&gs_lp=Egxnd3Mtd2l6LXNlcnAiEjExdHkgdXNpbmcgZmlsdGVyczIEECMYJzIFEAAY7wUyBRAAGO8FMgUQABjvBTIIEAAYgAQYogQyBRAAGO8FSMkNULIKWLIKcAJ4AJABAJgBPaABdKoBATK4AQPIAQD4AQGYAgOgAkTCAggQABiwAxjvBcICCxAAGIAEGLADGKIEwgIHECEYoAEYCpgDAIgGAZAGBZIHATOgB9UIsgcBMbgHQMIHAzIuMcgHAw&sclient=gws-wiz-serp

geeft voldoende resultaten.

Op hun eigen site is er ook een hele uitgebreide documentatie over hoe je met de verschillende template languages werkt, hoe je een project opzet en over de template features is er ook veel uitleg.

https://www.11ty.dev/docs/

## Compiling

De code compiled lekker (in iedergeval als je gebruik maakt van nunjucks en markdown, wat ik in mijn test heb gedaan.
Voor de CSS moest ik dit wel handmatig aanzetten met de volgende config instellingen:
```
eleventyConfig.addPassthroughCopy("./src/css");
eleventyConfig.addWatchTarget("./src/css/");
```
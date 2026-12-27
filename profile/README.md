<h1 align="center">Api-Wrappers</h1>

<p align="center">
  Type-safe TypeScript clients for anime, movie, TV, and game data.
</p>

| Package | What you get | Install |
| --- | --- | --- |
| [**anilist-wrapper**](https://github.com/Api-Wrappers/anilist-wrapper) | Anime, manga, characters, and user lists from AniList | `npm i @api-wrappers/anilist-wrapper` |
| [**tmdb-wrapper**](https://github.com/Api-Wrappers/tmdb-wrapper) | Movies, TV shows, people, images, and watch providers from TMDB | `npm i @api-wrappers/tmdb-wrapper` |
| [**igdb-wrapper**](https://github.com/Api-Wrappers/igdb-wrapper) | Games, platforms, companies, and release dates from IGDB | `npm i @api-wrappers/igdb-wrapper` |
| [**api-core**](https://github.com/Api-Wrappers/api-core) | The HTTP runtime under all three, for building your own client | `npm i @api-wrappers/api-core` |

```ts
import { AniList } from "@api-wrappers/anilist-wrapper";
import { IGDBClient } from "@api-wrappers/igdb-wrapper";
import { TMDB } from "@api-wrappers/tmdb-wrapper";

const anilist = new AniList();
const { Media } = await anilist.anime.getAnimeById(16498);

const tmdb = new TMDB(process.env.TMDB_ACCESS_TOKEN!);
const movie = await tmdb.movies.details(550, { append: ["credits"] });

const igdb = new IGDBClient({
  clientId: process.env.TWITCH_CLIENT_ID!,
  clientSecret: process.env.TWITCH_CLIENT_SECRET!,
});
const game = await igdb.games.findBySlug("elden-ring", { fields: ["name", "cover.image_id"] });
```

All three clients:

- give results the exact type of the fields or extras you asked for
- stay within the API's rate limit, and retry failed reads
- throw typed errors with the API's own explanation
- let you send a raw request for anything not covered
- run on Node.js 22 or newer, and Bun
- ship docs, examples, and an `llms.txt` for AI coding tools

## More

- [awesome-api-wrappers](https://github.com/Api-Wrappers/awesome-api-wrappers) is our list of good API clients in any language. Additions are welcome.
- Found a bug or missing something? Open an issue in the package's repository. Each has a `CONTRIBUTING.md`.

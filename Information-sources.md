This page lists (with their status) all websites used to obtain either technologies or indicators for those technologies.

**TODO** This list should be generated from GitHub issues mentionning potential data sources

**TODO** Document criterias making a website a potential candidate either as technology or as indicator source

This list uses the following emojis

### Legend
* 💡 idea
* 🚧 work in progress
* ✅ implemented
* ⛔️ will not be implemented
* 💻️ technology
* 📏 indicator

### Technologies and indicators
* 💻️💡 [StackShare](https://stackshare.io/) can be scraped, and may provide an API (see also the [tech stack file format](https://www.businesswire.com/news/home/20231108514442/en/StackShare-Introduces-The-Tech-Stack-File---The-Universal-Standard-for-Tech-Stack-Data-to-Power-New-AI-Capabilities-and-Partner-Ecosystem))
* 💻️💡 [Kandi](https://kandi.openweaver.com/kits) seems to provide some development kits that may list interesting technologies
* 💻️💡 [DB Engines](https://db-engines.com/en/ranking) provides a consistent list of databases that could be used as an interesting domain specific technology list
* [Libraries.io](https://libraries.io/) Provides a list of packages per deployment platform
  * 💻️✅ We currently use each described package as a technology 
  * 💻️🚧 We could use the list of package managers as technologies
* GitHub (provided the technology has a github repository)
  * 📏✅ Stargazers count per mont (interest of this indicator is discussed in [How Much Are GitHub Stars Worth to You?](https://the-guild.dev/blog/judging-open-source-by-github-stars))
  * 📏💡 Fork count per mont
  * 📏💡 Watchers count per mont
  * 📏💡 Number of commiters
  * 📏💡 h-index for these values - which may be computed as secondary indicators. See [GitHub Trends Analyzer](https://medium.com/@glebradchenko/how-i-decided-to-figure-out-which-technologies-are-popular-today-and-ended-up-creating-github-4135ed4b9ee4)
* Stackoverflow (provided the technology has an associated Stackoverflow tag)
  * 📏💡 Number of questions per month
  * 📏💡 Number of answers per month
  * 📏💡 Number of upvotes per month
* (various sources)
  * 📏💡 Number of downloads per month
* Reddit (provided the technology has an associated subreddit)
  * 📏💡 Number of messages per month
* LinkedIn 
  * 📏💡 Number of CV exposing this technology - will be hard


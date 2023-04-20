Welcome to the 🕷️ men 121 crawler wiki!

# Project Requirements

## Stage 2

1. Crawl the following web domains
* [ ] \*.ics.uci.edu/\*
* [ ] \*.cs.uci.edu/\*
* [ ] \*.informatics.uci.edu/\*
* [ ] \*.stat.uci.edu/\*

2. For crawled web pages, extract the following information
* [ ] # of unique pages (based on hostname)
* [ ] longest page (most # of words, ignoring HTML markup)
* [ ] 50 most common words (ignoring stop words), ordered by frequency
* [ ] \*.ics.uci.edu/\* subdomains, ordered alphabetically with # of unique pages for that subdomain
* [ ] list of URLs scraped (to add to frontier)

3. Follow the scraper requirements
* [ ] implement check to see if a web page is_valid (included in above domains)
* [ ] defragment returned URLs

### Hints / Tips
* use external libraries to parse HTML responses (BeautifulSoup, lxml)
* (optional) save URL / webpage to local disk in scraper

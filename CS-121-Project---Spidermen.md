Welcome to the 🕷️ men 121 crawler wiki!

# Project Requirements

## Stage 2

1. Crawl the following web domains
* [X] \*.ics.uci.edu/\*
* [X] \*.cs.uci.edu/\*
* [X] \*.informatics.uci.edu/\*
* [X] \*.stat.uci.edu/\*

2. For crawled web pages, extract the following information
* [X] # of unique pages (based on hostname)
* [X] longest page (most # of words, ignoring HTML markup)
* [X] 50 most common words (ignoring stop words), ordered by frequency
* [X] \*.ics.uci.edu/\* subdomains, ordered alphabetically with # of unique pages for that subdomain
* [X] list of URLs scraped (to add to frontier)

3. Follow the scraper requirements
* [X] honor politeness requirement
* [X] implement check to see if a web page is_valid (included in above domains)
* [X] defragment returned URLs
* [X] transform relative URLs to absolute URLs

4. Follow the crawler requirements
* [X] only crawl pages with high textual information content
* [ ] detect + avoid infinite traps
* [ ] detect + avoid similar sets of pages with no information
* [ ] detect redirects, index redirected content
* [X] detect + avoid dead URLs (200 status but no content)
* [ ] detect + avoid crawling very large files with low information value

5. Development requirements
* [X] add comments throughout code

6. Extra Credit
* [X] utilize GitHub (+1)
* [ ] checks + robots / sitemap file usage (+1)
* [ ] webpage similarity detection (exact / near) (+2)
* [ ] crawler multithreading (+5)

### Hints / Tips
* use external libraries to parse HTML responses (BeautifulSoup, lxml)
* (optional) save URL / webpage to local disk in scraper
* for crawler requirements, first monitor where it is going and then adjust behavior

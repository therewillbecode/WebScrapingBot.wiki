# Flow ( process is repeated for each project category)

1. run casperjs to scrape links from page and write all links to linksdata2.json
--- casperjs casp.js ---

2. Call function to parse JSON links from linksdata2.json
--- main.js ---

3. Scrape each parsed link and dump HTML body to rawProfileContent2.txt
--- main.js ---

4. Split dump from RawProfileContent.txt into individual projs and write to individualProjectsRaw.json
---- splitTxtEachProj.js ---

5. Read individualProjectsRaw.json and parse project attributes using Regex and push each set of attributes to 'projects' array
--- parseProjDatafromJson.js ---

6. Write projects array of objects to json
--- parseProjDatafromJson.js



To do
- ensure step 5 parses only the necessary data  
1. Gather all athletic shoe brand names from online : Create a csv file.
2. Identify cases where the aspect name is included in the title (e.g. If an abbreviation stands for a word that belongs to any tag then it is tagged accordingly. Example: "LV" stands for "Louis Vuitton", so it is tagged as "Marke" (brand).)
3. Identify potential misspellings (e.g. For instance, "Herrenshuhe" (a misspelling of "Herrenschuhe" (men’s shoes) ) should be tagged as "Abteilung" (department))
4. For abbreviations, search for all the unique interpretations of the abbreviation online. Retrieve a 1 line description of each interpretation and compare each interpretation (attention scores, cosine similarity) with the title to find the best matching interpretation.
5. One token can have multiple tags. So, find the top 3 potential tags for a token and rank the best tag based on context.
6. Special characters/Connectors should be tagged when they add meaning (e.g. Black & White -> meaningless VS Abercrombie & Fitch -> meaningful) ??
7. Create a csv file of connecing words (e.g. Prepositions, conjunctions) in both English and German (We can use POS tagging).
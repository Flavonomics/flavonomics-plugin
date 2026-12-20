---
name: flavonomics
description: Use Flavonomics for food and drink pairings, flavour notes and profiles, comparing ingredients or finding similar ones, recipe and cuisine evidence, what top restaurants and bars pair on their menus by ingredient, city or country, and the user's own drinks and dishes in their Flavonomics Studio.
---

Use the smallest relevant lookup. Send ingredient names and requested filters only. The Studio tools also take the recipe, brief or target the user gives for their own item. Respect dietary exclusions when presenting results. Do not use raw SQL for these workflows.

## Names and flavour profiles

- For uncertain names use resolve_ingredients. Check recognised wherever a result carries it, including other tools. When a match is uncertain, give plausible options and ask before using it.
- For what an ingredient tastes like use get_flavour_profiles. Report the taste scores and strongest notes as returned, out of 10. Use get_flavour_notes to list the notes or explain one.
- To set two or more ingredients side by side use compare_flavour_profiles. Report where they differ most, as returned.
- To order a list of ingredients by one note or taste (most bitter, least smoky) use rank_by_flavour_dimension. Rank on a note or a taste. A note family is a label, not a score.
- For ingredients that taste alike use find_similar_flavour_profiles. Similar taste is not a pairing. Do not present these as partners.

## Home-cooking recipes

- For ranked ideas use get_recommended_pairings. Set pairingScope to food, drink or both and honour the requested limit. Check the actual candidates for suitability. If a food search includes drinks, flag and omit them from food suggestions. Offer fewer results if necessary.
- For why ingredients work together use get_explanation_evidence. Translate dominant notes into everyday language. Distinguish measured scores from your culinary interpretation.
- Use get_flavour_associations to link dominant notes to associated facets. Keep notes distinct from ingredient names.
- For real recipe patterns use get_recipe_cooccurrence. Report the base ingredients, counts and percentages when present. Distinguish observed frequency from uplift against a baseline. Do not infer causation or treat frequency as a sensory score.
- For an ingredient within one cuisine use get_cuisine_ingredient_insights. It ranks pairings by frequency, by harmony and by overall score. Say which ranking you quote.

## Restaurant and bar menus (the Labs)

- For what top restaurants and bars do, use the Lab tools, which read real menus. Set lab to restaurant for dishes or bar for cocktails. Start with get_lab_overview for an open question, get_lab_ingredient_page for what venues pair with one to three ingredients, and get_lab_place_page for a city, country or region.
- For what sets a place's menus apart use get_lab_place_signatures. To compare two places pass against. Never divide the figures of two separate calls.
- For how one place or one venue pairs notes and ingredients against menus worldwide use get_lab_local_pairings. Quote a local figure with the items and venues behind it, and follow the caution in basis for a small place.
- For a Lab's most used ingredients use get_lab_ingredients. For every partner of one ingredient, ranked by how menus pair them, use get_lab_ingredient_partners.
- For pairs menus serve more or less often than expected, pairs that score well but menus pass over, and pairs by type use get_lab_pairing_patterns.
- For how chefs or bartenders combine flavour notes use get_lab_note_harmonies. For every note harmony between two or three ingredients, such as the data for a chart, use get_lab_pair_harmonies.
- For classic cocktails and what bars change in their twists use get_lab_classics. It reads the Bar Lab only.
- For one ingredient in dishes against cocktails use get_lab_ingredient_comparison.
- Report counts and shares as returned, and name the venue and city for any dish or cocktail you quote. Lab scores are out of 10. A lift of 1 means the same rate as the baseline the tool names. Say timesExpected as "N times as often as the company they keep predicts", never as times chance.
- When you quote a pair's score, name its pairing type from label (classic, established, avant-garde or ambitious). Do not call an avant-garde pairing a classic one.
- Report ingredient rows as returned. Many lists already count a brand or a kind under its family (a brand of gin under Gin), so do not merge or rename rows by hand.

## The user's Studio

- The Studio tools have studio in their name. They are present only when the user's account has Studio access switched on. If they are absent, say the Studio is not available in this session and do not stand in for it with other tools.
- The Studio is the user's own private drinks, dishes and components, each with a brief, a flavour target, trials and tastings. Start with get_studio_items, then get_studio_item for one item.
- To estimate how a blend will taste, and how close it comes to a target, use predict_studio_blend. To rank what could be added to a blend use suggest_studio_additions. Both save nothing. Present their results as estimates, not measurements.
- save_studio_item and add_studio_trial write to the user's Studio. Show what you will save and ask before each save. Use real amounts and units in a formulation.
- No Studio tool edits or deletes a trial, records a trial's tasting, changes a target or approves a spec. Tell the user those are done on the Flavonomics site.

## Presenting results

Keep the sources apart. The pairing, association, recipe and cuisine tools read home-cooking recipes. The Lab tools read menus. The Studio tools read the user's own work. Say which one a figure comes from.

Lead with the answer and add a practical use when helpful. Label original recipe ideas as suggestions. If a lookup fails, explain what could not be checked. Never invent evidence. Do not invoke tools for account changes, orders or simple editing.

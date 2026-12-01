---
name: chemistry-literature-search
description: Find published experimental precedents for chemical reactions or compounds, survey a synthetic method or reagent, or locate review articles. Use for questions such as “был ли прецедент”, “найди обзоры” or “has anyone reported this transformation?”, including requests specified by name or SMILES.
---

# Chemistry literature search

## Define what would answer the question

- **Reaction precedent.** Write down the substrate → product transformation and which details the user requires: reagent identity and role, substrate class, stereochemistry, or conditions. For a SMILES, identify the reacting functional groups and preserve specified stereochemistry when generating search names. A one-pot reductive amination and a reduction of an isolated imine can produce the same amine. Which counts depends on what the user asked.
- **Survey of a topic.** Map the main methods, substrate classes and limitations with representative primary studies. For a broad review, aim for roughly 20 representative works when the field supports it. Respect a requested count or time window.
- **Request for review articles.** Retrieve publications classified as reviews. Identify an Account or Perspective by its actual article type if included. For “latest”, rank by publication date. For a relative date window, give the cutoff and check boundary papers against their publication dates.

## Search

Use **Wiley Scholar Gateway and Machine Library on every literature search**. Discover the tools by service name in the current client and run a query in each available service. For a substantive search, also use the web to cover other publishers and verify the strongest hits.

| Source | How to query it |
| --- | --- |
| Wiley Scholar Gateway | Ask a complete research question using the transformation and reagent role. Use the supported publication-year filters when appropriate. Inspect the passage in context to see whether it describes the authors’ experiment or cites another group. |
| Machine Library | Search focused combinations of substrate, transformation and reagent, usually with the science filter. Quote exact titles or established phrases when their wording matters. Open promising documents or use in-document search to find the experimental passage. |
| Web and publisher sites | Search across publishers, including older work, alternate titles and accessible supporting information (SI). Follow the references of a close paper or review, and check later citing papers when priority, recency or a gap matters. Name Google Scholar only if it was actually searched. |

Start with the exact chemistry. Then vary a meaningful feature at a time: an alternative name or formula, the product class, an older name for the transformation, or a reference from a close paper. For example, search both “sodium hypophosphite” and “NaH2PO2”. Hypophosphorous acid and organic H-phosphinates can help find related papers. Record the reagent actually used in each experiment before assigning relevance.

If hits are sparse, broaden the vocabulary and follow citations before drawing a conclusion. One verified example can settle an existence question. For a survey, check missing methods and periods within scope. For a priority or novelty question, follow earlier citations even after finding a match. When a service fails or reaches a quota, record the reason, continue with the available sources and disclose the limitation. Distinguish an empty successful search from a service that could not run the query.

## Verify the paper and the experiment separately

1. **Identity.** Check a candidate DOI against the publisher’s article record or registration metadata such as Crossref. Match the title and authors, then reconcile journal and year (online-first and issue dates may differ). A resolving DOI can belong to a paper cited in the passage, a correction, or the SI. If it points elsewhere, search the exact title and author. If still unresolved, cite the stable article page or bibliographic reference and mark the DOI unverified. Never print a guessed DOI. Merge duplicate hits and link preprint and journal versions when they report the same work.
2. **Experimental evidence.** Locate the example in the primary article or its SI. If the article is paywalled or a scheme is missing from indexed text, try the publisher’s supplementary-data repository or an author-deposited copy. Record the scheme, table entry, example number or page. Tie substrate, product, reagents and result to that same experiment. Distinguish isolated yield, NMR/GC yield and conversion, and preserve the authors’ ee, er or dr notation. Keep a scope maximum with the substrate that gave it. If only an abstract is accessible, report what it establishes and identify which details remain unverified.
3. **Relevance.** A direct precedent demonstrates all features the user made essential. For an analogue, name the specific difference (salt, substrate, stereocontrol, reaction sequence, etc.). A proposed mechanism, a calculation or an untested substrate in a scope claim can inform a hypothesis. Identify that evidence explicitly. A review can point to the original experiment. Credit the group that performed it.

## Answer

Respond in the user’s language. For a precedent, lead with the strongest supported conclusion, then give the closest papers first. For each decisive example include the transformation, relevant conditions, measured outcome, location in the source and a verified DOI link or stable article link. If the search yielded only analogues, say “I found no direct precedent in the sources searched” and explain the closest match. For a possible novelty claim, include the terms, date range if bounded, citation trails checked and any access gaps.

For a survey, organize papers by chemistry and explain what distinguishes the methods. For a list of reviews, give each review’s scope and date. Keep the search history short unless the user asks for it. Flag an inaccessible source wherever it materially limits the answer.

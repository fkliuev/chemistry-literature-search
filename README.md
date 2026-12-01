**English** · [Русский](README.ru.md)

![An open scientific journal inside a flask against a red disk](assets/cover.jpg)

# Chemistry Literature Search

**Has anyone run this exact reaction?** This skill finds experimental precedents and points you to the substrate, conditions and yield in the paper or its supporting information (SI). It also surveys synthetic methods and finds review articles.

## Install in ChatGPT Desktop

> [!IMPORTANT]
> **Connect both Wiley Scholar Gateway and Machine Library before your first literature search.** The skill and the two connectors are installed separately. Paste the prompts below one at a time and complete each sign-in when prompted.

### 1. Connect Wiley Scholar Gateway

Open [Scholar Gateway in the ChatGPT directory](https://chatgpt.com/plugins/scholar-gateway) or paste this prompt into ChatGPT.

```text
Help me connect Wiley Scholar Gateway in ChatGPT.
Here is the Wiley app: https://chatgpt.com/plugins/scholar-gateway
If it is already connected, proceed to the test. Otherwise, show me where
to select Install or Connect and wait for me to sign in. Then use Scholar
Gateway to search for reviews of photocatalysis in organic synthesis.
Give me the title of one paper returned by Wiley. If the call fails, report the error.
```

![Connect ChatGPT in Wiley’s getting-started guide](assets/wiley-connect.png)

[Wiley’s connection guide](https://prod.webflow.wiley.com/en-kr/research/products/wiley-scholar-gateway/getting-started)

### 2. Connect Machine Library

The MCP endpoint is `https://mcp.machinelibrary.ai`. If Desktop has no option to add a server, open ChatGPT in a browser with the same account. Availability depends on your plan and workspace permissions. [Machine Library setup](https://machinelibrary.ai/mcp) · [OpenAI’s MCP guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

```text
Help me connect Machine Library in ChatGPT. Check whether machinelibrary_search
is available. If I need to add the server, guide me through Plugins → “+” →
Add custom MCP server in ChatGPT on the web. Use the name Machine Library
and the URL https://mcp.machinelibrary.ai. If admin access is required,
tell me which permission to request. After I sign in, use machinelibrary_search
to find a paper on organic photoredox catalysis. Return its title and link.
If the search is unavailable, tell me why.
```

![ChatGPT tab and server address on the Machine Library setup page](assets/machine-library.png)

*The ChatGPT tab in Machine Library’s guide. For the current Plugins menu, use the path in the prompt above.*

### 3. Install the skill

Open a new chat in ChatGPT Desktop and paste the full prompt.

```text
@skill-creator Create a skill named chemistry-literature-search from this file:
https://raw.githubusercontent.com/fkliuev/chemistry-literature-search/main/SKILL.md

Use the entire file. Preserve its name, description and instructions, including
the requirement to search both Wiley Scholar Gateway and Machine Library.
If you cannot open the link, ask me to attach SKILL.md. When the skill is ready,
prompt me to install it in ChatGPT.
```

Select **Install** when prompted. Find the installed skill under **Plugins → Skills**. If ChatGPT asks for the file, download [SKILL.md](https://raw.githubusercontent.com/fkliuev/chemistry-literature-search/main/SKILL.md) and attach it in the same chat. Skills availability depends on your account and workspace settings. [OpenAI’s skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

![Skills tab with Create with chat in the Add menu](assets/chatgpt-skills.png)

*Creating a skill via Add → Create with chat.* [Source: OpenAI](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

<details>
<summary><strong>Install in Codex or Claude Code</strong></summary>

For Codex, run this command in a terminal.

```sh
git clone https://github.com/fkliuev/chemistry-literature-search.git ~/.agents/skills/chemistry-literature-search
```

For Claude Code, change the destination to `~/.claude/skills/chemistry-literature-search`. To update a copy installed without Git, replace its [SKILL.md](SKILL.md).

</details>

## Example prompts

- “Find a one-pot reductive amination of an aldehyde using sodium hypophosphite. Which reagent did the authors use, and how did they measure the yield?”
- “Survey methods for photochemical cyclization of nitrones. Cite primary studies for each class of method.”
- “Find review articles on skeletal editing of heterocycles published in 2022–2025.”

## How to verify a result

### How much product was actually isolated?

> Find the experiment with 3-(trifluoromethyl)benzaldehyde and morpholine in the presence of hypophosphite. What was the isolated yield?

**52% (128 mg).** In the reductive amination using NaH₂PO₂·H₂O, Fatkulin and colleagues (J. Org. Chem., 2025) measured **89% by NMR** and isolated **52% after chromatography**. Both values belong to compound **3df** on page S9. [Paper](https://doi.org/10.1021/acs.joc.5c00962) · [Supporting information](https://doi.org/10.1021/acs.joc.5c00962.s001)

![Page S9 for 3df, with the NMR yield and isolated mass and yield highlighted](assets/3df-si-s9.png)

*Fatkulin et al., 2025, p. S9. Cropped and highlighted.* [Original SI](https://doi.org/10.1021/acs.joc.5c00962.s001) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

### Which catalyst gives the other triazole regioisomer?

> I have a terminal alkyne and an organic azide. Which catalyst gives a 1,5-disubstituted 1,2,3-triazole? Find primary papers for both regioisomers.

| Target | Published experiment |
| --- | --- |
| **1,4-disubstituted triazole** | Tornøe, Christensen and Meldal used Cu(I) for regiospecific cycloaddition in solid-phase peptide synthesis. [J. Org. Chem., 2002](https://doi.org/10.1021/jo011148j) |
| **1,5-disubstituted triazole** | Zhang and colleagues used **Cp*RuCl(PPh₃)₂** with organic azides and terminal alkynes, providing a direct precedent for the requested product. [JACS, 2005](https://doi.org/10.1021/ja054114s) |

**Cu(I) · 1,4.** Cropped abstract from Tornøe et al., with the regioisomer highlighted. [Paper](https://doi.org/10.1021/jo011148j)

![The copper paper identifies the 1,4-disubstituted product](assets/copper-triazole.png)

**Ru · 1,5.** Abstract excerpt from Zhang et al. in the HKUST research repository. [Authors’ record](https://researchportal.hkust.edu.hk/en/publications/ruthenium-catalyzed-cycloaddition-of-alkynes-and-organic-azides/)

![The ruthenium paper names the catalyst and 1,5-disubstituted product](assets/ruthenium-triazole.png)

### Does stereochemical information survive nitrogen deletion?

> Can a chiral pyrrolidine be converted to a cyclobutane with retention of stereochemical information? Give the yield, dr and ee for the same substrate.

**cis-47 → cis-48.** Scheme 1 gives **24% yield, dr > 20:1 and ee = 97%**. The discussion gives **ee > 97%** for the same product. The adjacent spirooxindole example **43 → 44** gave **46% yield and ee = 97%**. [Hui et al., JACS, 2021 · Scheme 1 and discussion](https://pmc.ncbi.nlm.nih.gov/articles/PMC8603356/)

![Scheme 1 showing 43 to 44 and cis-47 to cis-48 with the measurements for each product](assets/cyclobutane-scheme.jpg)

*Hui et al., 2021. Cropped from Scheme 1.* [Original](https://doi.org/10.1021/jacs.1c10175) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

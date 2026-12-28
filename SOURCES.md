# Calc AI v1.0

I pretrained the model on text from the following sources.

- [Simple English Wikipedia](https://simple.wikipedia.org/wiki/Main_Page), November 2023 dump, by Wikipedia contributors. I filtered the articles by topic and used titles for questions the model should decline. [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [SciQ](https://huggingface.co/datasets/allenai/sciq), Welbl, Liu and Gardner, Allen Institute for AI. I used the supporting passages. [CC BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/)
- [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories), Eldan and Li. I sampled the V2 stories. [CDLA-Sharing 1.0](https://cdla.dev/sharing-1-0/)

I generated the calculator questions and tool calls in code. NVIDIA Nemotron 3 Ultra and Qwen3.5-9B helped generate alternative question wordings.

Element data comes from the [PubChem periodic table](https://pubchem.ncbi.nlm.nih.gov/periodic-table/), retrieved 7 September 2026. The calculator add-in uses [fxSDK and gint](https://git.planet-casio.com/Lephenixnoir/gint) and [OpenLibm](https://github.com/JuliaMath/openlibm).
# Awesome In Vitro Gametogenesis [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

A curated[^curation_details] list of awesome resources on in vitro gametogenesis[^definition_ivg].

![](./assets/ivg.jpg) [^image_attribution]

[^definition_ivg]: (from Wikipedia, see citation at the bottom) **In vitro gametogenesis** (**IVG**) is the generation of functional [gametes](https://en.wikipedia.org/wiki/Gamete 'Gamete') — eggs and sperm — from [pluripotent stem cells](https://en.wikipedia.org/wiki/Pluripotent_stem_cell 'Pluripotent stem cell') or other cell types outside the body, recapitulating the gametogenesis pathway in culture. The process typically proceeds through [primordial germ cell](https://en.wikipedia.org/wiki/Primordial_germ_cell 'Primordial germ cell')-like cells (PGCLCs) induced from [induced pluripotent stem cells](https://en.wikipedia.org/wiki/Induced_pluripotent_stem_cell 'Induced pluripotent stem cell'), which are then matured into oocytes or spermatozoa, often by aggregation with gonadal somatic cells into reconstituted ovaries or testes. In landmark work, the laboratories of Katsuhiko Hayashi and Mitinori Saitou reconstituted the entire mouse female germ line in vitro, producing fertile offspring from stem-cell-derived eggs. Human IVG remains pre-clinical, having reached oogonia- and prospermatogonia-like stages but not yet mature human gametes. IVG is widely discussed as a future [assisted reproductive technology](https://en.wikipedia.org/wiki/Assisted_reproductive_technology 'Assisted reproductive technology') with profound scientific, ethical, and legal implications. CITATION: Wikipedia contributors. "Gametogenesis." Wikipedia. Accessed June 16, 2026..

[^curation_details]: This list follows specific scoping guidelines. **Foundational Articles & Reviews** collects the landmark primary papers and authoritative reviews defining the field. **Methods** covers published step-by-step induction and reconstitution protocols. **Companies** lists biotech startups commercializing IVG and stem-cell-based reproduction. **Organizations** lists the labs and centers driving the science. **Ethics & Policy** covers consensus reports, guidelines, and bioethics and law analyses. **Journals** covers venues most likely to publish IVG work. **Education** covers explainers and primers for non-specialists. Mouse-model detail is included where it anchors human translation; general stem-cell tooling is intentionally light. Reproductive-technology and embryo-screening applications are covered by awesome-reprogenetics and awesome-preimplantation-genetic-diagnosis.

[^image_attribution]: Image via Wikimedia Commons (Public domain), credit: Id711 (English Wikipedia). Source: <https://commons.wikimedia.org/wiki/File:Human_embryonic_stem_cell_colony_phase.jpg>.

## Contents

- [Foundations](#foundations)
- [Methods](#methods)
- [Companies](#companies)
- [Organizations](#organizations)
- [Ethics & Policy](#ethics--policy)
- [Journals](#journals)
- [Education](#education)
- [People](#people)
- [Related Awesome Lists](#related-awesome-lists)
- [Code of Conduct](#code-of-conduct)

## Foundations

- [Hayashi et al. — Reconstitution of the Mouse Germ Cell Specification Pathway in Culture (Cell, 2011)](https://www.cell.com/fulltext/S0092-8674(11)00771-9) - Established the EpiLC→PGCLC induction route from mouse stem cells, yielding cells that produce functional sperm and fertile offspring.
- [Hayashi et al. — Offspring from Oocytes Derived from in Vitro Primordial Germ Cell-like Cells in Mice (Science, 2012)](https://www.science.org/doi/10.1126/science.1226889) - The female counterpart: mouse PGCLCs in reconstituted ovaries mature into fertilizable oocytes yielding fertile pups.
- [Hikabe et al. — Reconstitution in vitro of the entire cycle of the mouse female germ line (Nature, 2016)](https://www.nature.com/articles/nature20104)[^ivg-hikabe-et-al-reconstitution-in-vitro-of-the-entire-cycle-of-the-mouse-female-germ-line-nature-2016] - Generated fully functional mouse oocytes entirely in culture, closing the complete female germline cycle in a dish.
- [Irie et al. — SOX17 Is a Critical Specifier of Human Primordial Germ Cell Fate (Cell, 2015)](https://www.cell.com/cell/fulltext/S0092-8674(14)01583-9) - Surani-lab landmark identifying SOX17 as the key human germ-cell fate determinant, diverging from the mouse regulator.
- [Sasaki et al. — Robust In Vitro Induction of Human Germ Cell Fate from Pluripotent Stem Cells (Cell Stem Cell, 2015)](https://www.cell.com/cell-stem-cell/fulltext/S1934-5909(15)00299-4) - Saitou-lab protocol generating human PGCLCs via incipient mesoderm-like cells; the workhorse human IVG induction method.
- [Tang et al. — A Unique Gene Regulatory Network Resets the Human Germline Epigenome for Development (Cell, 2015)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4459712/) - Defined the SOX17/BLIMP1 network and genome-wide demethylation distinguishing the human germline epigenome from mouse.
- [Yamashiro et al. — Generation of human oogonia from induced pluripotent stem cells in vitro (Science, 2018)](https://www.science.org/doi/10.1126/science.aat1674) - Showed human PGCLCs differentiate into oogonia-like cells in reconstituted ovaries over months with hallmark epigenetic reprogramming.
- [Murase et al. — In vitro reconstitution of epigenetic reprogramming in the human germ line (Nature, 2024)](https://www.nature.com/articles/s41586-024-07526-6)[^ivg-murase-et-al-in-vitro-reconstitution-of-epigenetic-reprogramming-in-the-human-germ-line-nature-2024] - Established BMP signalling as the driver differentiating human PGCLCs into mitotic pro-spermatogonia and oogonia with massive expansion.
- [Saitou & Hayashi — Mammalian in vitro gametogenesis (Science, 2021)](https://www.science.org/doi/10.1126/science.aaz6830)[^ivg-saitou-hayashi-mammalian-in-vitro-gametogenesis-science-2021] - The definitive cross-species review covering methods, mouse/primate/human differences, and reproductive-medicine implications.
- [Tang et al. — Specification and epigenetic programming of the human germ line (Nature Reviews Genetics, 2016)](https://www.nature.com/articles/nrg.2016.88) - Authoritative Surani-lab review of human germline specification and epigenetic reprogramming.

## Methods

- [Hayashi & Saitou — Generation of eggs from mouse embryonic stem cells and induced pluripotent stem cells (Nature Protocols, 2013)](https://www.nature.com/articles/nprot.2013.090) - Foundational stepwise protocol for mouse PGCLC induction and aggregation with ovarian somatic cells to make functional eggs.
- [Hayashi et al. — Reconstitution of mouse oogenesis in a dish from pluripotent stem cells (Nature Protocols, 2017)](https://www.nature.com/articles/nprot.2017.070) - The fully in-vitro reconstituted-ovary route to mature oocytes, including in-vitro differentiation culture conditions.
- [Morohaku et al. — Development of fertile mouse oocytes from mitotic germ cells in vitro (Nature Protocols, 2017)](https://www.nature.com/articles/nprot.2017.069) - In-vitro differentiation culture protocol for deriving fertilizable oocytes from fetal-ovary germ cells.
- [Yamashiro et al. — Generation of human oogonia from induced pluripotent stem cells in culture (Nature Protocols, 2020)](https://www.nature.com/articles/s41596-020-0297-5) - Saitou-lab human protocol: hiPSC to incipient mesoderm-like cells to hPGCLCs to xenogeneic reconstituted ovary to derive oogonia.
- [Ishikura et al. — In vitro reconstitution of the whole male germ-cell development from mouse pluripotent stem cells (Cell Stem Cell, 2021)](https://www.cell.com/cell-stem-cell/fulltext/S1934-5909(21)00342-8) - Complete in-vitro male germline cycle via reconstituted testes yielding fertile offspring.
- [Hwang et al. — Reconstitution of prospermatogonial specification in vitro from human induced pluripotent stem cells (Nature Communications, 2020)](https://www.nature.com/articles/s41467-020-19350-3) - Reconstituted-testis method differentiating human PGCLCs into prospermatogonia-like cells.
- [Sybirna et al. — A monolayer platform to generate and purify primordial germ-like cells in vitro (Nature Communications, 2023)](https://www.nature.com/articles/s41467-023-41302-w) - Simplified 2D human PGCLC induction and purification using dynamic WNT and retinoic-acid modulation.

## Companies

- [Conception (Conception Biosciences)](https://www.conception.bio/) - Berkeley company combining stem-cell biology and engineering to create human eggs from induced pluripotent stem cells.
- [Gameto](https://www.gametogen.com/) - Women's-health biotech whose lead product Fertilo uses iPSC-derived ovarian support cells to mature eggs ex vivo for IVF.
- [Dioseve](https://dioseve.com/en/) - Tokyo company inducing directly induced oocyte-like cells (DIOLs) and ovarian somatic cells from iPSCs.
- [Ovelle Bio](https://ovelle.bio/) - Boston startup pursuing human in-vitro oogenesis from iPSCs; reports the first meiotic oogonia-like cells from human iPSCs.
- [Vitra Labs](https://www.vitra.bio/) - San Francisco startup developing media to mature eggs outside the body without hormone stimulation.

## Organizations

- [Kyoto University — ASHBi (Saitou Lab)](https://ashbi.kyoto-u.ac.jp/) - WPI institute where Mitinori Saitou's group pioneers reconstitution of the human and mouse germ-cell lineage from pluripotent stem cells.
- [Osaka University — Germline Genetics (Hayashi Lab)](https://www.med.osaka-u.ac.jp/pub/gcb/lab/en) - Katsuhiko Hayashi's group reconstituting functional gametes and fertile offspring from stem cells.
- [UCLA — Clark Lab](https://clark.mcdb.ucla.edu/) - Amander Clark's lab differentiates eggs and sperm from human pluripotent stem cells and studies germline epigenetic reprogramming.
- [UCSF — Laird Lab](https://lairdlab.ucsf.edu/) - Diana Laird's lab studies germ-cell development, selection, environmental effects on gametes, and ovarian aging.
- [University of Cambridge — Azim Surani (Cambridge Reproduction)](https://www.repro.cam.ac.uk/people/professor-azim-surani) - Azim Surani studies mammalian germline establishment and human primordial germ-cell specification.
- [University of Pennsylvania — Sasaki Lab (Penn Vet)](https://www.vet.upenn.edu/directory/kotarosasaki/) - Kotaro Sasaki's lab reconstitutes human germline and urogenital development from pluripotent stem cells.
- [Weizmann Institute — Hanna Lab](https://www.weizmann.ac.il/molgen/hanna/) - Jacob Hanna's lab works on naive pluripotency and stem-cell-derived embryo models adjacent to IVG.
- [ISSCR (International Society for Stem Cell Research)](https://www.isscr.org/) - Global nonprofit advancing stem-cell science and ethics; publisher of Stem Cell Reports and the field's research guidelines.

## Ethics & Policy

- [NASEM — In Vitro Derived Human Gametes as a Reproductive Technology (2023)](https://nap.nationalacademies.org/catalog/27259/) - National Academies workshop surveying IVG science and its scientific, ethical, legal, and regulatory considerations.
- [ISSCR Guidelines for Stem Cell Research and Clinical Translation (Lovell-Badge et al., 2021)](https://www.cell.com/stem-cell-reports/fulltext/S2213-6711(21)00263-0) - The field's principal governance framework; classifies IVG as a reportable, specially reviewed activity.
- [Nuffield Council on Bioethics — In Vitro Gametogenesis: Ethical and Policy Questions (2025)](https://cdn.nuffieldbioethics.org/wp-content/uploads/NCOB-In-Vitro-Gametogenesis-Report-FINAL.pdf) - Dedicated Nuffield review of the ethical and policy questions raised by future human uses of IVG.
- [Adashi, Hayashi & Cohen — Ethical and legal challenges in assisted same-sex conception through IVG (Nature Medicine, 2024)](https://www.nature.com/articles/s41591-023-02689-7) - Perspective on IVG's specific ethical and legal questions for same-sex couples.
- [Suter — In vitro gametogenesis: just another way to have a baby? (Journal of Law and the Biosciences, 2016)](https://academic.oup.com/jlb/article/3/1/87/1751270) - Influential law-and-bioscience analysis of IVG's reproductive and legal implications.
- [Notini, Gyngell & Savulescu — Drawing the line on in vitro gametogenesis (Bioethics, 2020)](https://onlinelibrary.wiley.com/doi/full/10.1111/bioe.12679) - Normative bioethics paper on where to set limits for IVG.

## Journals

- [Cell Stem Cell](https://www.cell.com/cell-stem-cell/home) - Cell Press flagship publishing most landmark human and mouse IVG and PGCLC papers.
- [Stem Cell Reports](https://www.cell.com/stem-cell-reports/home) - Open-access official ISSCR journal for stem-cell research including germline differentiation and IVG protocols.
- [Nature](https://www.nature.com/nature/) - Flagship multidisciplinary journal that published several major IVG milestones.
- [Science](https://www.science.org/journal/science) - AAAS flagship publishing high-impact germ-cell reconstitution studies and the definitive IVG review.
- [Development](https://journals.biologists.com/dev) - Leading developmental-biology journal that regularly publishes germ-cell specification work.
- [Biology of Reproduction](https://academic.oup.com/biolreprod) - Society for the Study of Reproduction journal focused on mechanistic gametogenesis and reproduction.
- [Human Reproduction](https://academic.oup.com/humrep) - ESHRE flagship for human reproductive research relevant to IVG translation.
- [Nature Reviews Molecular Cell Biology](https://www.nature.com/nrm/) - Key source of authoritative reviews on germline development and reprogramming.

## Education

- [The Niche — A close look at in vitro gametogenesis (Paul Knoepfler)](https://ipscell.com/2025/02/a-close-look-at-in-vitro-gametogenesis-or-ivg-making-sperm-eggs-from-stem-cells-to-have-kids/) - Accessible explainer from UC Davis stem-cell scientist Paul Knoepfler's widely read blog.
- [Wikipedia — Gametogenesis](https://en.wikipedia.org/wiki/Gametogenesis) - Encyclopedia overview whose in-vitro section is the canonical entry point for IVG concepts and feasibility.
- [Nature — Making babies with lab-grown eggs and sperm](https://www.nature.com/articles/d41586-025-03391-z) - Reputable news explainer summarizing the state and prospects of human IVG.
- [Singularity Hub — Scientists Just Inched Closer to Lab-Made Human Eggs and Sperm](https://singularityhub.com/2024/05/31/scientists-just-inched-closer-to-lab-made-human-eggs-and-sperm/) - Public-facing feature explaining the 2024 human-germline reprogramming breakthrough.
- [Lancaster University — Future of Human Reproduction: In Vitro-Derived Gametes](https://www.lancaster.ac.uk/future-of-human-reproduction/major-themes/in-vitro-derived-gametes/) - Academic research-center primer on IVG science and its societal questions.

## People

- [Diana Laird](https://github.com/LairdLabUCSF) - UCSF. Studies germ-cell developmental potential, environmental effects on gametes, and ovarian aging.

## Related Awesome Lists

- [Awesome Reprogenetics](https://github.com/O957/awesome-reprogenetics) - IVG as a pillar of the broader reprogenetics continuum.
- [Awesome Preimplantation Genetic Diagnosis](https://github.com/O957/awesome-preimplantation-genetic-diagnosis) - Clinical genetic testing of embryos downstream of IVG-enabled conception.
- [Awesome Genome-Wide Association Studies](https://github.com/O957/awesome-genome-wide-association-studies) - GWAS and polygenic scores behind embryo selection.
- [Awesome Genetic Engineering](https://github.com/O957/awesome-genetic-engineering) - CRISPR tools and synthetic biology adjacent to germline work.
- [Awesome Lifespan Extension](https://github.com/O957/awesome-lifespan-extension) - Shared iPSC and regenerative-biology foundations.
- [Awesome Bioinformatics](https://github.com/danielecook/Awesome-Bioinformatics) - Bioinformatics libraries, software, and data resources.
- [Awesome Assisted Reproduction Technology](https://github.com/O957/awesome-assisted-reproduction-technology) - IVF, ICSI, and clinical assisted-reproduction procedures and registries.
- [Awesome Bioethics](https://github.com/O957/awesome-bioethics) - Foundational texts, organizations, and journals in bioethics.
- [Awesome Human Germline Editing](https://github.com/O957/awesome-human-germline-editing) - Heritable genome-editing science, the He Jiankui affair, and governance.
- [Awesome Polygenic Scores](https://github.com/O957/awesome-polygenic-scores) - Polygenic score construction, catalogs, and applications.
- [Awesome Single Cell](https://github.com/seandavi/awesome-single-cell) - Software and data resources for single-cell sequencing used to benchmark in vitro germ cells.

## Contributing

Notice anything missing that would be a good fit? If interested in contributing, please see the [contributing file](./CONTRIBUTING.md) for further direction.

If you find this list useful, please consider starring the repository.

## Code of Conduct

Please see the [code of conduct](./CODE_OF_CONDUCT.md).

[^ivg-hikabe-et-al-reconstitution-in-vitro-of-the-entire-cycle-of-the-mouse-female-germ-line-nature-2016]: The first fully in-vitro mouse oogenesis; see the reconstituted-ovary [protocol (Hayashi et al. 2017)](https://doi.org/10.1038/nprot.2017.070) to reproduce it.

[^ivg-murase-et-al-in-vitro-reconstitution-of-epigenetic-reprogramming-in-the-human-germ-line-nature-2024]: The current human frontier; flags reprogramming-resistant loci (notably the inactive X) as a key remaining barrier. [Nature](https://doi.org/10.1038/s41586-024-07526-6).

[^ivg-saitou-hayashi-mammalian-in-vitro-gametogenesis-science-2021]: Start here for the field's overall logic and open problems before diving into primary papers.

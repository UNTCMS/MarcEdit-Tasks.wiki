# 6xx_deletes Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/6eec98afaccbaca72706bd599757ca15c1d1ba95/6xx_deletes.task

## Scope
Deletes invalid 6xx fields

## Steps
Deletes any 6xx field with a first indicator of 1,2,3,4,5, or 6.
```
Add/Delete field utility
Field: 6xx
Field data: ^=6.{5}[123456]
General options: Use regular expression
```

Deletes any 6xx field using the AIATSIS language thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2aiatsisl
General options: Match case
```

Deletes any 6xx field using the AIATSIS place thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2aiatsisp
General options: Match case
```

Deletes any 6xx field using the AIATSIS subject thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2aiatsiss
General options: Match case
```

Deletes any 6xx field using the Arbetslivsbibliotekets tesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2albt
General options: Match case
```

Deletes any 6xx field using the Australian thesaurus of education descriptors (ATED)
```
Add/Delete field utility
Field: 6xx
Field data: $2ated
General options: Match case
```

Deletes any 6xx field using the bcl thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2bcl
General options: Match case
```

Deletes any 6xx field using the BIC standard subject categories
```
Add/Delete field utility
Field: 6xx
Field data: $2bicssc
General options: Match case
```

Deletes any 6xx field using the Bilindex: a bilingual Spanish-English subject heading list
```
Add/Delete field utility
Field: 6xx
Field data: $2bidex
General options: Match case
```

Deletes any 6xx field using BISAC subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2bisacsh
General options: Match case
```

Deletes any 6xx field using the British Library - Map library subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2blmlsh
General options: Match case
```

Deletes any 6xx field using Canadian subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2cash
General options: Match case
```

Deletes any 6xx field using the Zhong guo fen lei zhu ti ci biao (di er ban) = Chinese classified thesaurus 
```
Add/Delete field utility
Field: 6xx
Field data: $2cct
General options: Match case
```

Deletes any 6xx field using the Catalogage des documents cartographiques: forme et structure des vedettes noms géographiques - NF Z 44-081
```
Add/Delete field utility
Field: 6xx
Field data: $2cdcng
General options: Match case
```

Deletes any 6xx field using the cjh
```
Add/Delete field utility
Field: 6xx
Field data: $2cjh
General options: Match case
```

Deletes any 6xx field using the Soubor vĕcných autorit Národní knihovny ČR = CZENAS thesaurus: a list of subject terms used in the National Library of the Czech Republic
```
Add/Delete field utility
Field: 6xx
Field data: $2czenas
General options: Match case
```

Deletes any 6xx field using the Deskryptory Biblioteki Narodowej = National Library of Poland descriptors
```
Add/Delete field utility
Field: 6xx
Field data: $2dbn
General options: Match case
```

Deletes any 6xx field using the DDC retrieval and indexing terminology; posting terms with hierarchy and KWOC
```
Add/Delete field utility
Field: 6xx
Field data: $2ddcrit
General options: Match case
```

Deletes any 6xx field using Drama: specialtesaurus för teater och dans
```
Add/Delete field utility
Field: 6xx
Field data: $2drama
General options: Match case
```

Deletes any 6xx field using the Defense Technical Information Center thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2dtict
General options: Match case
```

Deletes any 6xx field using the ECLAS thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2eclas
General options: Match case
```

Deletes any 6xx field using the Energy data base: subject categories and scope
```
Add/Delete field utility
Field: 6xx
Field data: $2edbsc
General options: Match case
```

Deletes any 6xx field using the E4Libraries Category Headings
```
Add/Delete field utility
Field: 6xx
Field data: $2eflch
General options: Match case
```

Deletes any 6xx field using the Encabezamientos de materia de la Biblioteca Nacional de España
```
Add/Delete field utility
Field: 6xx
Field data: $2embne
General options: Match case
```

Deletes any 6xx field using the Encabezamientos de materia de la Biblioteca Complutense
```
Add/Delete field utility
Field: 6xx
Field data: $2embucm
General options: Match case
```

Deletes any 6xx field using the Thesaurus of ERIC descriptors
```
Add/Delete field utility
Field: 6xx
Field data: $2ericd
General options: Match case
```

Deletes any 6xx field using the Eurovoc thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2eurovoc
General options: Match case
```

Deletes any 6xx field using Faceted application of subject terminology
```
Add/Delete field utility
Field: 6xx
Field data: $2fast
General options: Match case
```

Deletes any 6xx field using the Thesaurus der Bibliothek der FES / FES
```
Add/Delete field utility
Field: 6xx
Field data: $2fes
General options: Match case
```

Deletes any 6xx field using FinMeSH
```
Add/Delete field utility
Field: 6xx
Field data: $2fmesh
General options: Match case
```

Deletes any 6xx field using the First Nations House of Learning subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2fnhl
General options: Match case
```

Deletes any 6xx field using the FamilySearch subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2fssh
General options: Match case
```

Deletes any 6xx field using the Gemeinsame Normdatei
```
Add/Delete field utility
Field: 6xx
Field data: $2gnd
General options: Match case
```

Deletes any 6xx field using the gtlm
```
Add/Delete field utility
Field: 6xx
Field data: $2gtlm
General options: Match case
```

Deletes any 6xx field using the GOO-trefwoorden thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: \$2gtt$
General options: Use regular expressions
```

Deletes any 6xx field using the GOO-trefwoorden thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: \$2gtt[^g].*
General options: Use regular expressions
```

Deletes any 6xx field using the Hennepin County Library cumulative authority list
```
Add/Delete field utility
Field: 6xx
Field data: $2henn
General options: Match case
```

Deletes any 6xx field using the hilcc
```
Add/Delete field utility
Field: 6xx
Field data: $2hilcc
General options: Match case
```

Deletes any 6xx field using the U.S. Geological Survey water-supply paper 2294: hydrologic basins unit codes
```
Add/Delete field utility
Field: 6xx
Field data: $2huc
General options: Match case
```

Deletes any 6xx field using the HUMORD
```
Add/Delete field utility
Field: 6xx
Field data: $2humord
General options: Match case
```

Deletes any 6xx field using the Thesaurus IDS Basel Bern
```
Add/Delete field utility
Field: 6xx
Field data: $2idsbb
General options: Match case
```

Deletes any 6xx field using the Thesaurus IDS Nebis Zentralbibliothek Zürich
```
Add/Delete field utility
Field: 6xx
Field data: $2idszbz
General options: Match case
```

Deletes any 6xx field using the INIS: thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2inist
General options: Match case
```

Deletes any 6xx field using the International thesaurus of refugee terminology
```
Add/Delete field utility
Field: 6xx
Field data: $2itrt
General options: Match case
```

Deletes any 6xx field using the Język haseł przedmiotowych Biblioteki Narodowej = National Library of Poland subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2jhpb
General options: Match case
```

Deletes any 6xx field using the Język haseł przedmiotowych KABA = KABA subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2jhpk
General options: Match case
```

Deletes any 6xx field using the Kihon kenmei hyômokuhyô = [Japan Library Association] Basic subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2jlabsh
General options: Match case
```

Deletes any 6xx field using the KVINNSAM ämnesordsregister = KVINNSAM subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2kao
General options: Match case
```

Deletes any 6xx field using the Lista de assuntos referente ao programa de cadastramento automatizado de livros da USP
```
Add/Delete field utility
Field: 6xx
Field data: $2larpcal
General options: Match case
```

Deletes any 6xx field using the Children's subject headings in Library of Congress subject headings: supplementary vocabularies
```
Add/Delete field utility
Field: 6xx
Field data: $2lcshac
General options: Match case
```

Deletes any 6xx field using the Llista d'encapçalaments de matèria en català
```
Add/Delete field utility
Field: 6xx
Field data: $2lemac
General options: Match case
```

Deletes any 6xx field using the Lista de encabezamientos de materia para bibliotecas
```
Add/Delete field utility
Field: 6xx
Field data: $2lemb
General options: Match case
```

Deletes any 6xx field using the Land Tenure Center Library list of subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2ltcsh
General options: Match case
```

Deletes any 6xx field using marcgt
```
Add/Delete field utility
Field: 6xx
Field data: $2marcgt
General options: Match case
```

Deletes any 6xx field using MeSH supplementary records
```
Add/Delete field utility
Field: 6xx
Field data: $2mesh
General options: Match case
```

Deletes any 6xx field using the National Agricultural Library subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2nal
General options: Match case
```

Deletes any 6xx field using the National Emergency Training Center thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2netc
General options: Match case
```

Deletes any 6xx field using ngl
```
Add/Delete field utility
Field: 6xx
Field data: $2ngl
General options: Match case
```

Deletes any 6xx field using the National Library of Israel authority file
```
Add/Delete field utility
Field: 6xx
Field data: $2nli
General options: Match case
```

Deletes any 6xx field using the Nederlandse Thesaurus van Auteursnamen
```
Add/Delete field utility
Field: 6xx
Field data: $2nta
General options: Match case
```

Deletes any 6xx field using the Base de donneés PASCAL: plan de classement = PASCAL database classification scheme
```
Add/Delete field utility
Field: 6xx
Field data: $2pascal
General options: Match case
```

Deletes any 6xx field using the Guide to the project management body of knowledge (PMBOK guide) 
```
Add/Delete field utility
Field: 6xx
Field data: $2pmbok
General options: Match case
```

Deletes any 6xx field using Peoplefrom.co.uk - Demonyms of the United Kingdom
```
Add/Delete field utility
Field: 6xx
Field data: $2pplt
General options: Match case
```

Deletes any 6xx field using the Queens Library Spanish language subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2qlsp
General options: Match case
```

Deletes any 6xx field using radfg
```
Add/Delete field utility
Field: 6xx
Field data: $2radfg
General options: Match case
```

Deletes any 6xx field using the RAMEAU: répertoire d'autorité-matière encyclopédique et alphabétique unifié
```
Add/Delete field utility
Field: 6xx
Field data: $2ram
General options: Match case
```

Deletes any 6xx field using the Répertoire d'autorités-sujet de l'UQAM
```
Add/Delete field utility
Field: 6xx
Field data: $2rasuqam
General options: Match case
```

Deletes any 6xx field using the Renib [base de datos de autoridad]
```
Add/Delete field utility
Field: 6xx
Field data: $2renib
General options: Match case
```

Deletes any 6xx field using the Māori subject headings thesaurus - Ngā Ūpoko Tukutuku
```
Add/Delete field utility
Field: 6xx
Field data: $2reo
General options: Match case
```

Deletes any 6xx field using the Indexation matiéres RERO
```
Add/Delete field utility
Field: 6xx
Field data: $2rero
General options: Match case
```

Deletes any 6xx field using the Répertoire de vedettes-matière
```
Add/Delete field utility
Field: 6xx
Field data: $2rvm
General options: Match case
```

Deletes any 6xx field using the Svenska ämnesord
```
Add/Delete field utility
Field: 6xx
Field data: $2sao
General options: Match case
```

Deletes any 6xx field using the Svenska barnboksinstitutets ämnesordslista
```
Add/Delete field utility
Field: 6xx
Field data: $2sbiao
General options: Match case
```

Deletes any 6xx field using the Subject categorization guide for defense science and technology
```
Add/Delete field utility
Field: 6xx
Field data: $2scgdst
General options: Match case
```

Deletes any 6xx field using the Schools online thesaurus (ScOT)
```
Add/Delete field utility
Field: 6xx
Field data: $2scot
General options: Match case
```

Deletes any 6xx field using the Sears list of subject headings
```
Add/Delete field utility
Field: 6xx
Field data: $2sears
General options: Match case
```

Deletes any 6xx field using the Svenska filminstitutets tesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2sfit
General options: Match case
```

Deletes any 6xx field using the Subject headings in business and economics
```
Add/Delete field utility
Field: 6xx
Field data: $2shbe
General options: Match case
```

Deletes any 6xx field using the SIPRI library thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2sipri
General options: Match case
```

Deletes any 6xx field using the Splošni slovenski geslovnik
```
Add/Delete field utility
Field: 6xx
Field data: $2ssg
General options: Match case
```

Deletes any 6xx field using the Standard-Thesaurus Wirtschaft = STW thesaurus for economics
```
Add/Delete field utility
Field: 6xx
Field data: $2stw
General options: Match case
```

Deletes any 6xx field using the Schlagwortnormdatei
```
Add/Delete field utility
Field: 6xx
Field data: $2swd
General options: Match case
```

Deletes any 6xx field using the Tesauro de la Biblioteca HispÃ¡nica de la Biblioteca AECID
```
Add/Delete field utility
Field: 6xx
Field data: $2tesbhaecid
General options: Match case
```

Deletes any 6xx field using Thema
```
Add/Delete field utility
Field: 6xx
Field data: $2thema
General options: Match case
```

Deletes any 6xx field using the Thesaurus de la Universitat de Barcelona
```
Add/Delete field utility
Field: 6xx
Field data: $2thub
General options: Match case
```

Deletes any 6xx field using the Subject heading authority list
```
Add/Delete field utility
Field: 6xx
Field data: $2tlsh
General options: Match case
```

Deletes any 6xx field using the Transportation research thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2trt
General options: Match case
```

Deletes any 6xx field using the UK standard library categories
```
Add/Delete field utility
Field: 6xx
Field data: $2ukslc
General options: Match case
```

Deletes any 6xx field using the University of Michigan Transportation Research Institute structured thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2umitrist
General options: Match case
```

Deletes any 6xx field using the UNBIS name authority list
```
Add/Delete field utility
Field: 6xx
Field data: $2unbisn
General options: Match case
```

Deletes any 6xx field using the UNBIS thesaurus
```
Add/Delete field utility
Field: 6xx
Field data: $2unbist
General options: Match case
```

Deletes any 6xx field using the vgmsgg
```
Add/Delete field utility
Field: 6xx
Field data: $2vgmsgg
General options: Match case
```
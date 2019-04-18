Avancement du Projet Fondation Phase 2

# Analyse node.js
cd /Users/laurentpottier/Documents/LP/Recherches/Projet_Fondation/Stage_Mahdi/WebVersionV1.5.3/
node serveur.js 

# 1	Synthèse (voir document « Synthèse des signatures.docx »)
# 2	Analyse Pop Plinn pour ACP
Rq : erreur de téléchargement : Analyse à partir de Alan Stivell PopPlinn (1971).mp3 => réparé en enlevant les parenthèses et les espaces
Cas d’un fichier stéréo et mp3 : pas de problème
## 2.1	Noms des fichiers d’analyse
Modification du fichier python (fftToTriangleV6_6.py) pour le calcul des signatures, format temporel. Le format des temps est repris comme dans Max.
Analyses stockées dans « Analyses13bWeb »
Fichiers de type : AlanStivell_PopPlinn_1971m.wav_sr44100_deb00_00_00_t02_50_pas02_50.txt
Début en min_sec_centieme, dur (t) et pas en sec_centieme
## 2.2	Document Flash : AlanStivell_PopPlinn_1971.fla
Faire ressortir les variations et contrastes. Les modes devraient être un bon outil.
Détecté un bug dans le code (figure ci-dessus), les fichiers n’étaient pas triés ! Résultats après tri (figures ci-dessous). 
Cf. (dans Langages&Maths/Anaconda) Analyse3PopPlinnMedianes.py
Analyse3PopPlinnMedianes.ipynb
## 2.3	Ecarts-types
Il faut ajouter et soustraire (resp les ecarthigh et ecartow)
## 2.4	Slope
Slope avec Anaconda (formule de Peeters vérifiée), sans intérêt, reprends exactement le centroid !
Autre problème : slope, la pente spectrale suit exactement le centroid ??
Test avec ZSA, il y a une erreur q part.

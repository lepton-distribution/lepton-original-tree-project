# lepton-original-tree-project

Greffon de type `projet` de la graine de référence `original-tree`
(`lepton-distribution/lepton-seed.scions`, branche `original-tree`) : le projet de démonstration
`lepton-basic`, extrait de `sys/user/tauon-basic` du noyau
(`lepton-distribution/lepton-original-tree.scions`). Greffé à la racine du trunk par sa racine
`scion/` (clé scion `project-lepton-basic`) :

- `scion/sys/user/lepton-basic/lepton-greffon.json` : manifeste du greffon (type `projet`) ;
- `scion/sys/user/lepton-basic/etc/mkconf_tauon_basic_<carte>.xml` : XML mklepton des cartes
  portées (`qemu_mps2`, `nucleo_f439zi`, `nucleo_wl55jc1`, `stm32f746g_disco`,
  `samd21_xplained_pro`), cités par les presets du noyau (`LEPTON_MKCONF`) ;
- `scion/sys/user/lepton-basic/etc/<carte>/.boot`, `.init` : fichiers copiés dans l'image par
  mklepton (`src_file`).

Les XML gardent leur nom d'origine (`tauon_basic`). Le reste de `sys/user/tauon-basic`
(configuration Olimex du test hôte de mklepton, `src/bin`, en-têtes d'autres cartes) reste dans
le noyau.

Un projet créé par `lepton seed new` peut partir de l'un de ces XML :
`lepton seed new <projet> --mkconf ~/lepton/trunk/sys/user/lepton-basic/etc/mkconf_tauon_basic_qemu_mps2.xml …`
(XML lu dans le trunk d'un rootstock de la graine de référence, copié dans le greffon projet).

Mise à jour d'un rootstock de la graine de référence : `scion seed-update` (graine) **avant**
`scion graft-update` (greffons) ; un noyau à jour sans la graine à jour a des presets sans XML.

Licence : Mozilla Public License 2.0 (`LICENSE`), celle du noyau d'où viennent ces fichiers.

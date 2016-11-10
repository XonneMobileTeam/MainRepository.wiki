## Gestione BRANCH:
* Branch "master" - usato solo per sorgenti del software in produzione
* Branch "develop_xxx" - nomenclatura per rami di sviluppo
* Branch "master_vxxx" - usato solo per sorgenti del software in produzione, in versioni diverse qualora sia necessario mantenere i riferimenti

_Ogni volta che passiamo in produzione (pubblicazione), mergiamo il ramo relativo da "develop_xxx" a "master_vxxx"_

## Gestione TAG:
**Utilizziamo i TAG per specificare i deploy come segue:**
* deploy alpha (es. "release_alpha_vxxxx_bxxx")
* deploy beta (es. "release_beta_vxxxx_bxxx")
* deploy produzione (es. "release_prod_vxxxx_bxxx")

Manteniamo "vivi" solo i rami che vogliamo manuntenere nel tempo, tutti gli altri rami temporanei o creati per i singoli interventi e attività possiamo mantenerli in locale ma andranno rimossi dal repository remoto.

### Pentru fiecare task pe care il facem, ne vom face cate un branch cu nume reprezentativ (ex: daca cineva se ocupa de pagina pentru donatii monetare va face un branch cu numele "PIU_donatii_monetare").
 ### Pentru fiecare commit, explicam exact ce am facut, sa nu existe munca redundanta. 
###  Pentru a face merge branch-ului pe care am lucrat, urmam pasii:

    * git checkout develop

    * git pull --rebase

    * git log

    * git checkout 'your branch'

    * git rebase develop

    * -> conflicts

    * git add -u

    * git commit -m "Merged branch... into ..."

    * git push origin 'your branch' --force

   ###  Dupa acesti pasi, fiecare poate face pull request direct de pe gitHub.

###     Am facut branch-ul de develop de la care pornim si in care o sa le adaugam si pe celelalte pe rand.



   
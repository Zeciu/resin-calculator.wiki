1. Ar fi bine sa tinem noi datele proiectelor (poze + json-ul cu masuratori si contururi) pe server.
In primul rand, daca un client zice ca nu i-a calculat bine aplicatia, putem vedea si datele introduse, sa stim daca a gresit clientul ceva sau a gresit aplicatia.  
In al doilea rand, pentru ca putem invata lucrui noi din cum folosesc ei aplicatia.  
In al treilea rand pentru ca vedem ce fel de lucrari mai fac altii.  
Ca sa putem face asta, trebuie sa avem Login si Identity Management.

2. Feedback entry  
Dupa ce au calculat si turnat, ii convingem cumva sa se intoarca in aplicatie sa scrie cat a fost consumul real.  
Daca a fost o eroare mare, ne putem trimmite o notificare automata, sa ne uitam si noi la proiect sa vedem ce s-a intamplat.
Si poate chiar le dam un loc in care sa isi faca notite in aplicatie, cu informatii ce cred ei ca a fost cauza eroarii.  

3. **DONE** Teste automate  
Ca sa putem face publicare automata

4. Sa publicam aplicatia automat cu conditia sa fi trecut testele.  
Nu neaparat automat, poate sa putem apasa pe un buton "Build and Deploy", cand vrem noi.

5. O pagina cu o "lista de proiecte" per utilizator.
Dar asta presupuna sa avem login si identity management.

6. **DONE** Login si Identity Management.

7. GDPR compliance

8. Imaginea este integrata in JSON-ul proiectului.
Cand facem punctul 1, trebuie sa o salvam separat, face JSON-ulul sa fie prea mare, fara niciun motiv.

9. Trebuie sa schimb scriptul de deployment ca suge.
Vom folosi AWS CDK si Python in loc de shell script si aws cli.
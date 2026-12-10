# Edicio docent del trimestre de les unitats

En Seguiment docent > Unitats habilitades, seleccioneu el trimestre de cada unitat i feu clic en Guardar trimestres. La mateixa assignacio es mostra en el mapa de l'alumnat, la fitxa de la unitat i l'avaluacio.

Firebase guarda el pla, l'acces i la comanda docent en una transaccio. El worker existent projecta nomes les cel·les Trimestre de les unitats afectades i en comprova els valors. La pantalla mostra si Sheets te una sincronitzacio pendent o un error. El tancament del trimestre afectat espera la confirmacio de Sheets.

El manifest release/teacher-unit-terms.json identifica la base publica, la font completa, el patch i els hashes dels fitxers. El patch conte el codi font i les tres proves dirigides. Cal aplicar-lo sobre la font completa indicada en el manifest. La branca publica conte el runtime compilat i les dues copies de Code.gs.

Publicacio prevista: verificar la versio activa i el punt de retorn, publicar primer Apps Script en el mateix deployment i despres Pages. Les Rules i la configuracio publica es conserven. Abans de publicar cal verificar en lectura la pestanya Unitats i el trigger actiu.

Retorn: recuperar l'arbre de Pages anterior amb un revert coordinat i comprovar que no queden comandes teacher_set_unit_terms pendents abans de tornar a Apps Script v30. Si una comanda esta pendent, reconciliar-la amb el worker compatible abans de tornar a la versio anterior. Conservar les dades i les revisions ja registrades.


## Module 2 
## A- Les composants d'Un prompt efficace 
- Un prompt efficace contient généralement 4 composants essentiels :

### 🔑 1. **Contexte (Contexte / Rôle / Cadre)**

➡️ Définir le cadre dans lequel l’IA doit répondre.
Exemple :

* *"Tu es un professeur de mathématiques qui explique à des élèves de Terminale."*
* *"Tu es un développeur expert en Vue.js."*

👉 Ça aide l’IA à adopter le **ton** et le **niveau de détail** attendu.

---

### 🔑 2. **Instruction claire (Tâche précise)**

➡️ Dire exactement ce que tu veux.
Exemple :

* Mauvais : *"Explique-moi Docker."*
* Bon : *"Explique-moi Docker en 5 points simples, avec un exemple concret."*

👉 Plus c’est **précis**, mieux l’IA répond.

---

### 🔑 3. **Contrainte (Format / Style / Limite)**

➡️ Indiquer sous quelle forme tu veux la réponse.
Exemple :

* *"Réponds sous forme de tableau."*
* *"Fais un résumé en moins de 100 mots."*
* *"Donne-moi le code en JavaScript avec commentaires."*

👉 Les contraintes guident le **style et la structure**.

---

### 🔑 4. **Exemple(s) (Few-shot prompting)**

➡️ Donner un modèle ou un exemple de ce que tu attends.
Exemple :

* *"Voici un exemple de JSON d’utilisateur : {id: 1, name: 'Alice'} ; génère-moi 10 autres similaires."*
* *"Explique comme dans cet exemple : 'Docker est comme une boîte qui contient une appli et tout ce qu’il faut pour la faire tourner'."*

👉 Les exemples aident l’IA à **imiter ton format ou ton style**.

---

✅ **Structure type d’un prompt efficace** :

```text
[Contexte] : Tu es un professeur de maths.  
[Instruction] : Explique le théorème de Pythagore.  
[Contrainte] : Répond en 3 étapes simples.  
[Exemple] : Comme si tu parlais à un élève de 15 ans.
```

---
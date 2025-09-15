# TD et TP 3: Creation d'un site de generation de SVG
## Objectifs pédagogiques

L'objectif de cette semaine est de créer un site intégrant une IA générative pour la création de SVG. Nous utiliserons le fournisseur d'inférence HuggingFace pour accéder à des modèles LLM. Nous apprendrons également comment créer et effectuer des appels à des API côté serveur pour des raisons de sécurité.

## Utilisation de HuggingFace inference povider

[HuggingFace](https://huggingface.co/) est une plateforme collaborative dédiée à l'intelligence artificielle, spécialisée dans le partage de modèles de machine learning. Elle permet aux utilisateurs d'accéder facilement à des modèles pré-entraînés, de les tester, de les intégrer dans leurs applications et de contribuer à la communauté open source. Il est devenu une sorte de “GitHub de l’IA”.

**Étapes à suivre :**

1. Créez un compte personnel sur [HuggingFace](https://huggingface.co/).
2. Cliquez sur votre image de profil en haut à droite, puis sélectionnez `Access Tokens`.
3. Créez un nouveau `Access Token` en cochant la case `Make calls to Inference Providers`. Conservez ce token, il vous servira pour accéder aux modèles. Vous pouvez toujours créer un nouveau.
4. Vous disposez d’un crédit gratuit de 0,10 $ pour tester les modèles. Le coût dépend du modèle choisi et de la longueur du prompt et de la réponse générée.

**Découverte des modèles :**

- Parcourez la liste des modèles pour choisir celui qui vous intéresse. Par exemple, sélectionnez `meta-llama/Llama-3.1-8B-Instruct` et cliquez sur `open playground`.
![llama3](image.png)
![playground](image-playground.png)
- Dans la section de gauche, ajoutez un prompt système, par exemple :  
    `You are an SVG generation tool. Generate only the SVG code without any explanation.`
- Dans le champ du prompt, demandez la génération d’un objet, par exemple :  
    `a red car`
- Copiez le résultat obtenu et affichez-le sur le site [SVGViewer](https://www.svgviewer.dev) pour visualiser le SVG.
- Essayez également un modèle plus puissant, comme `deepseek-ai/DeepSeek-V3.1`.
- Essayez 2 ou 3 autres modèles et noter celui avec le meilleur résultat pour l'utiliser après dans votre site.

> **Remarque :** La réponse générée peut être influencée par l’historique de la conversation. Pensez à l’effacer si vous changez de prompt ou de modèle.


## Création du site
1. Créez un site avec deux pages :
    - `index.astro`: la page principale
    - `generator.astro`: la page de génération

2. Dans `generator.astro`, créez une interface qui contient trois `div` en utilisant Tailwind CSS et DaisyUI :
    - Une avec un `textarea` et un `button` pour entrer le prompt de l'utilisateur
    - Une pour afficher le code généré
    - Une pour afficher le SVG

    Par exemple :
    ![page generator](image-ui.png)

- Faites un commit puis un push

> **Important :** L’appel à l’API d’inférence de Hugging Face doit se faire côté serveur afin de ne pas exposer votre token d’accès. Pour cela, nous allons créer un `API endpoint` et l’appeler depuis le client avec la fonction `fetch`.

3. Pour commencer, créez un fichier nommé `.env` à la racine de votre projet. Ce fichier va contenir vos informations sensibles, comme vos clés d’API.
```
HF_TOKEN = "VOTRE_ACCESS_TOKEN"
HF_URL = https://router.huggingface.co/v1
```
Le fichier .env contient des informations sensibles (le access token), il ne doit jamais être partagé publiquement. Assurez-vous que .env est dans gitignore pour que Git ignorera ce fichier lors des commits et des pushes.

Dans la suite, nous allons créer un endpoint. Un endpoint est une route API qui permet au serveur, au lieu de retourner une page HTML, de renvoyer d’autres types de contenu, comme par exemple du JSON, du texte, des images, etc. 

1. Lisez la documentation sur les endpoints dans astro: [Astro endpoints](https://docs.astro.build/en/guides/endpoints/)

2. Créez le fichier `src/api/generateSVG.js` avec le contenu suivant:
```js
// src/pages/api/generate-svg.js
import { OpenAI } from 'openai';

// Récupération du token d'accès à partir des variables d'environnement
const HF_TOKEN = import.meta.env.HF_TOKEN;

// Fonction exportée pour gérer les requêtes POST
export const POST = async ({ request }) => {
    console.log(request); // Affiche la requête dans la console pour le débogage
    
    // Extraction du prompt du corps de la requête
    const { prompt } = await request.json();
    // Initialisation du client OpenAI avec l'URL de base et le token d'API
    const client = new OpenAI({
      baseURL: import.meta.env.HF_URL,
      apiKey: HF_TOKEN,
    });
    
    // ................
    const chatCompletion = await client.chat.completions.create({
    model: NOM_MODEL,
    messages: [
      {
          role: "system", 
          content: "You are an SVG code generator. Generate SVG code for the following prompt." 
      },
        {
            role: "user",
            content: prompt,    
        },
    ],
  });
    // ...............

    // Récupération du message généré par l'API
    const message = chatCompletion.choices[0].message.content || "";
    console.log('message', message); // Affiche le message généré dans la console pour le débogage
    
    // Recherche d'un élément SVG dans le message généré
    const svgMatch = message.match(/<svg[\s\S]*?<\/svg>/i);
    // Retourne une réponse JSON contenant le SVG ou une chaîne vide si aucun SVG n'est trouvé
    return new Response(JSON.stringify({ svg: svgMatch ? svgMatch[0] : "" }), {
      headers: { "Content-Type": "application/json" },
    });
};
```

Le code de ce fichier met en place un endpoint serveur pour générer du code SVG à partir d’un prompt texte. Le prompt est envoyé depuis le client via une requête POST en JSON en utilisant fetch. Il renvoie au client uniquement le code SVG généré, prêt à être affiché dans une page HTML.

7. Maintenant l'endpoint est prêt. Nous utiliserons la fonction `fetch` pour appeler cette endpoint en envoyant le prompt de l'utilisateur. Pour faire, ajoutez le script suivant dans la page `generate.astro`:

```js
<script>
    //@ts-nocheck
	
	async function generateSVG(prompt) {
		console.log('Generating SVG for prompt:', prompt);
		const res = await fetch('/api/generateSVG', {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' },
			body: JSON.stringify({ prompt }),
		});
		const data = await res.json();
		return data.svg;
	}

	async function handleSubmit() {
        let prompt = "";
        let svgCode = "";
        const promptElement = document.getElementById("user-prompt");
        prompt = promptElement ? promptElement.value : "";
        console.log('submitted: ', prompt); // message affiché sur votre console d'inspecteur dans le navigateur
        const svgContainer = document.getElementById("svg-container");
        let svgOutput = document.getElementById("svg-output");
        svgCode = await generateSVG(prompt);
        console.log('svgCode: ', svgCode);
        svgOutput.textContent = svgCode;
        svgContainer.innerHTML = svgCode;
        generateButton.disabled = false;

	}
    const generateButton = document.getElementById("generate-button");
	if (generateButton) {
		generateButton.addEventListener("click", handleSubmit);
	}
</script>
```

Assurez-vous que les IDs correspondent à ceux présents dans votre HTML.

8. 	Ajoutez un loading spinner et désactivez le bouton pendant que vous attendez la réponse du serveur, au bon endroit dans la fonction `handleSubmit()` :
```js
svgContainer.innerHTML = `<span class="loading loading-ring loading-xl"></span>`;
generateButton.disabled = true;
```

- Faites un commit puis un push

Si vous avez du temps restant, ajoutez un bouton permettant d’enregistrer les codes SVG avec un nom choisi par l’utilisateur dans une collection PocketBase, puis affichez-les sur une troisième page.
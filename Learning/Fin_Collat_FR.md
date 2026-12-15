# Fin Collat

## Qu'est-ce que le financement collatéralisé ?

Le financement collatéralisé consiste, pour une partie, à emprunter de l'argent en fournissant des actifs en garantie (collatéral) afin de réduire le risque du prêteur.

Si l'emprunteur ne peut pas rembourser le prêt, le prêteur peut saisir ou vendre le collatéral pour récupérer son argent.

Il est couramment utilisé par les banques d'investissement, les institutions financières et les grandes entreprises.

**Les intérêts existent toujours, bien sûr.** Le collatéral ne remplace pas les intérêts. Il offre simplement une protection supplémentaire au prêteur.

---

## Exposition

Lorsqu'une banque prête de l'argent, elle a une **exposition**, c'est-à-dire un montant qu'elle pourrait perdre si la contrepartie ne rembourse pas.

**Exemple :**

- La banque prête 10 M€ → exposition initiale = 10 M€
- L'emprunteur fournit un collatéral → le collatéral protège la banque contre cette exposition

Le collatéral peut être constitué d'actifs tels que du cash, des obligations d'État, des obligations d'entreprise ou d'autres titres éligibles.

Le collatéral existe principalement pour réduire le **risque de crédit de contrepartie**, c'est-à-dire le risque que la contrepartie fasse défaut avant d'avoir rempli ses obligations financières.

Si la contrepartie fait défaut, le détenteur du collatéral peut le vendre ou le conserver pour recouvrer le montant dû.

La transaction crée l'exposition. Le collatéral protège contre l'exposition.

Le collatéral réduit le risque, mais ne l'élimine pas complètement, car la valeur du collatéral peut baisser ou celui-ci peut être difficile à vendre.

---

## Haircut (décote)

Le haircut, c'est « la banque qui se protège en exigeant PLUS de collatéral que la valeur du prêt ».

Un haircut est le pourcentage déduit de la valeur de marché du collatéral.

Avec un haircut de 10 %, 100 € de collatéral sont reconnus comme 90 €.

Par conséquent, pour couvrir une exposition de 100 € avec un haircut de 10 %, il faut :

soit x = valeur de collatéral nécessaire

x - 10 % x = 100

x(1 - 0,1) = 100

x = 100 / 0,9

x = 111,11 € de collatéral

---

## Convention-cadre (Master Agreement)

Les opérations de financement collatéralisé reposent sur des standards appelés conventions-cadres (master agreements) qui définissent la structure de ces opérations.

Une convention-cadre (MA) est un contrat juridique entre deux parties qui définit *comment elles traiteront l'une avec l'autre* pour toutes les transactions couvertes par cet accord.

Au lieu de signer un nouveau contrat pour chaque opération, la banque et le client disent :

> Signons UN seul grand accord qui couvre TOUT ce que nous ferons ensemble.

### 🔑 Les éléments les plus importants qu'elle contient

Chaque opération (trade) a son propre montant, son taux d'intérêt, son collatéral, son haircut et ses dates, mais toutes les opérations suivent les règles communes de la même convention-cadre.

**L'opération contient les détails économiques :**

- Combien est emprunté ?
- Quel collatéral est déposé ?
- Quel est le haircut ?
- Quel est le taux d'intérêt ?
- Quelles sont les dates de début et d'échéance ?

**La convention-cadre contient les règles juridiques et opérationnelles pour les cas où les choses ne se passent pas normalement, par exemple :**

- Qu'est-ce qui constitue un défaut ?
- Que se passe-t-il si l'emprunteur ne rembourse pas ?
- Le prêteur peut-il vendre le collatéral après un défaut ?
- Que se passe-t-il si la valeur du collatéral baisse ?
- Comment toutes les opérations ouvertes sont-elles clôturées et calculées après un défaut ?
- Quelle législation nationale s'applique ?
- Comment les litiges sont-ils traités ?

### ✅ Quels produits sont autorisés

- Repo
    - Repurchase agreement (pension livrée) : prêt collatéralisé déguisé en achat/vente ; la banque achète le collatéral à un prix inférieur, puis le client le rachète à un prix supérieur ; la différence correspond aux intérêts, c'est-à-dire au profit.
- Dérivés
- Prêt de titres
    - Le client emprunte un titre (généralement une action) et le restitue ensuite.

### ✅ Comment le risque est mesuré

- Règles de calcul de l'exposition

### ✅ Règles de collatéral

Elle définit :

- Le collatéral éligible ✅
- Les haircuts ✅
- Le seuil (threshold) ✅
- La fréquence des appels de marge ✅

👉 Tout ce dont nous avons parlé plus haut vient d'ICI

### ✅ Ce qui se passe quand quelque chose tourne mal

**Exemple :**

- Le client fait défaut
- Il manque un paiement

👉 L'accord définit :

- La banque peut-elle saisir le collatéral ?
- Comment clôturer les positions ?

# Produits :

Les produits sont les types de transactions du financement collatéralisé.
Ils définissent la structure de base de l'opération :

- Qu'est-ce qui est prêté : **de l'argent ou des titres ?**
- Que fournit l'autre partie en échange ?
- Comment et quand les actifs sont-ils restitués ?

```text
Une convention-cadre
├── Repo 1 = une transaction de financement collatéralisé
├── Repo 2 = une autre transaction de financement collatéralisé
└── Repo 3 = une autre transaction de financement collatéralisé
```

L'opération définit toujours les détails plus fins, comme :

- le montant exact ;
- le collatéral spécifique ;
- le haircut ;
- le taux d'intérêt ;
- la date de début ;
- la date d'échéance ;

## 1- Repo

Repo signifie repurchase agreement (pension livrée).

Un repo est un produit de financement collatéralisé dans lequel une partie :

1. vend des titres pour recevoir du cash ;
2. s'engage à racheter les mêmes titres, ou des titres équivalents, plus tard ;
3. les rachète pour un montant légèrement supérieur.

Cela fonctionne ainsi :

A veut emprunter de l'argent à B. A vend à B des titres d'une valeur de 111,11 €, comptés comme 100 € après un haircut de 10 %, en échange de 100 € en cash. A reçoit l'argent, et B reçoit les titres. À l'échéance, A rachète les titres en payant 100 € plus les intérêts du repo, versés en une seule fois.

## 2- Reverse Repo (prise en pension) :

C'est la vision de l'autre partie, celle qui achète les titres puis les revend (le prêteur). Si A fait un repo avec B, B fait un reverse repo avec A.

## 3- Prêt de titres (Securities Lending)

Dans le prêt de titres, l'emprunteur veut emprunter des titres, pas de l'argent.

A veut emprunter à B des titres d'une valeur de 100 €. A dépose à B un collatéral d'une valeur de 111 €, puis, à l'échéance, restitue les titres, les frais de prêt étant payés à l'échéance.

L'emprunteur a généralement besoin des titres temporairement, par exemple pour finaliser une autre transaction. Le prêteur perçoit une commission sur des titres qui resteraient autrement inutilisés.

**Différence avec le repo :** dans un repo, on emprunte du cash, pas des titres.

## 4- Prêt sur marge (Margin Lending)

Dans le prêt sur marge, une banque prête de l'argent à un client pour qu'il puisse acheter ou détenir des titres.

Les titres du portefeuille du client servent de collatéral pour le prêt en cash.

**Exemple :**

- Argent propre du client : 40 €
- Argent emprunté : 60 €
- Total des actions achetées : 100 €

Les actions achetées sont conservées en garantie du prêt de 60 €.
Le client paie des intérêts sur les 60 € empruntés.
Supposons que les actions passent de 100 € à 70 €. La protection de la banque a diminué, alors que le client doit toujours 60 €.

La banque peut alors émettre un **appel de marge (margin call)**, exigeant du client qu'il :

- fournisse du cash supplémentaire ;
- fournisse davantage de titres ;
- ou rembourse une partie du prêt.

**Le prêt sur marge consiste à emprunter de l'argent pour financer des titres, ces titres servant de collatéral.**

# Dérivés

## 1- La séparation architecturale : financement vs dérivés

Les produits financiers se divisent en deux grands modèles de conception, selon le type de risque qu'ils modélisent.

### 🏦 Modèle A : Financement sécurisé (Repos, prêt sur marge, prêt de titres)

- **Ce que c'est :** Un mécanisme de prêt simple où du cash ou des titres sont explicitement empruntés dès le départ.
- **Pourquoi c'est « normal/simple » :** Il représente un passif statique. Une partie sort un actif du bâtiment, et l'autre partie conserve un véritable dépôt de garantie pour couvrir ce montant de prêt précis.
- **Bouclier contre le risque :** Utilise un haircut statique initial pour garantir que la valeur de marché du collatéral est toujours supérieure à la dette fixe.

### 📈 Modèle B : Dérivés

- **Ce que c'est :** Un contrat bilatéral entre deux parties qui suit un indice mobile, sans que de l'argent ou des actifs ne soient empruntés au départ.
- **Pourquoi c'est différent :** Il représente un passif dynamique. L'obligation financière est créée au fil du temps, entièrement par les mouvements du marché.

---

## 2. Qu'est-ce qu'un dérivé ?

Un dérivé est un contrat financier dont la valeur est entièrement déterminée par (ou « dérivée » de) l'évolution du prix d'un actif sous-jacent, d'un indice ou d'un taux (par ex. une action, une matière première comme le pétrole, ou un taux d'intérêt).

- Il sépare le risque de prix de la propriété physique de l'actif.
- Au lieu d'acheter l'actif physique, les parties conviennent contractuellement de se payer la différence en cash à mesure que le prix de l'actif évolue dans le temps.

---

## 3. La nouvelle définition du collatéral financier pour les dérivés

Dans le financement sécurisé, le collatéral est un dépôt de garantie adossé à un *principal de prêt fixe*.

Dans le contexte des dérivés :

> Le **collatéral financier** est un outil d'atténuation du risque de crédit agissant comme une **garantie de bonne exécution (performance bond)** pour couvrir un *pari fluctuant*.

Il ne finance rien. C'est un tampon échangé entre les parties pour prouver qu'elles ont la santé financière nécessaire pour honorer leurs obligations contractuelles si leur position continue de perdre de la valeur.

---

## 4. Les deux piliers du collatéral des dérivés : IM et VM

Comme les passifs des dérivés évoluent en continu, les systèmes reposent sur deux couches de collatéral distinctes :

- **Initial Margin (IM, marge initiale) — *Le tampon :***
    - Échangée au jour 1 (début de l'opération).
    - Calculée à l'aide d'algorithmes de risque complexes (comme ISDA SIMM) basés sur la volatilité historique.
    - Sert de bouclier d'urgence pour couvrir les pertes potentielles de liquidation si une contrepartie fait soudainement faillite.
- **Variation Margin (VM, marge de variation) — *L'égalisateur quotidien :***
    - Échangée de manière récurrente, chaque jour.
    - Suit la fluctuation quotidienne du contrat.
    - La partie perdante transfère du cash ou des obligations à la partie gagnante toutes les 24 heures afin de ramener à zéro le risque net en cours entre elles.

---

## 5. Le cycle de vie d'un contrat dérivé et l'échange de collatéral

Un aperçu étape par étape de l'évolution des données et de l'état du collatéral tout au long du cycle de vie, avant l'échéance du contrat :

1. **Jour 1 : Ouverture de l'opération**
    - La valeur actuelle nette (NPV) du contrat est exactement de 0 $. Aucun cash ne circule.
    - Les deux parties déposent leur marge initiale (IM) sur un compte de conservation ségrégué, auprès d'un tiers neutre.
2. **Du jour 2 à l'échéance : la boucle quotidienne**
    - Les prix du marché changent. Le système recalcule qui gagne et qui perd.
    - Si le contrat évolue en votre faveur, la contrepartie vous remet de la marge de variation (VM) en déposant du cash/des obligations sur le compte de collatéral.
    - Si le marché repart dans l'autre sens le lendemain, vous restituez ce collatéral et vous devrez peut-être déposer le vôtre si la position devient négative.
3. **Échéance : règlement final**
    - Le contrat se termine. Le solde net final en cash est transféré au gagnant.
    - Tout le collatéral détenu (IM et VM accumulée) est libéré et restitué en toute sécurité à ses propriétaires d'origine.

---

## 6. Pourquoi le Mark-to-Market (MTM) est crucial

Le Mark-to-Market (MTM) est le moteur de mutation d'état qui recalcule la valeur de liquidation actuelle du contrat à partir des flux de marché en direct. Sans MTM, le pipeline quotidien de collatéral s'effondre complètement.

- **Atténuation du risque :** Au lieu de laisser s'accumuler une dette cachée et impayable sur un contrat de plusieurs années (ce qui crée un risque de défaut systémique catastrophique), le MTM force le système à constater les pertes chaque jour.
- **L'analogie d'ingénierie :**

    > Le MTM est une boucle d'intégration continue (CI/CD). On effectue de petits micro-ajustements quotidiens, de sorte que si une contrepartie fait défaut, elle ne fait défaut que sur la volatilité d'une seule journée, plutôt que sur une dette gigantesque accumulée sur 5 ans.

---

## 7. Études de cas réels : la motivation business

### ✈️ Cas A : Pourquoi une compagnie aérienne (ex. Delta) utilise des dérivés

- **L'objectif :** Verrouiller des coûts d'exploitation prévisibles (kérosène).
- **Le montage :** Delta signe un contrat avec une banque pour fixer le prix du carburant à 70 $ le baril.
- **Le scénario « perdant » :** Le prix du carburant sur le marché s'effondre à 40 $. Le compte dérivé de Delta affiche d'énormes pertes MTM, et l'entreprise est contrainte de déposer des millions de VM quotidienne à la banque.
- **La réalité business :** Delta est parfaitement heureuse de perdre son pari sur le dérivé. Pourquoi ? Parce que ses avions se remplissent désormais d'un carburant incroyablement bon marché à 40 $ dans de vrais aéroports. Les économies de l'activité physique effacent complètement la perte numérique sur le dérivé. C'est une couverture (hedge) parfaite, comme une assurance.

### 🏦 Cas B : Pourquoi une banque d'investissement prend l'opération

Les banques d'investissement ne sont pas des parieurs directionnels ; ce sont des teneurs de marché qui bâtissent des architectures automatisées pour extraire un revenu sans risque.

- **Le spread :** La banque fixe le prix du contrat légèrement au-dessus de la vraie valeur de marché (par ex. vendre à Delta à 70,50 $ alors que le taux du marché est de 70,00 $), empochant une marge nette sur la transaction.
- **Couverture dos à dos (back-to-back) :** À la milliseconde où Delta accepte l'opération, l'algorithme automatisé de la banque route une opération inverse vers un producteur d'énergie souhaitant vendre à 69,50 $. La banque transfère instantanément le risque, verrouillant une marge de profit garantie.
- **Optimisation du collatéral :** La banque regroupe les milliards de collatéral en cash (IM/VM) présents dans ses systèmes et les place dans des repos overnight sur titres d'État ultra-sûrs pour percevoir un rendement d'intérêt continu.

## 8- Types/exemples de dérivés :

Ils sont classés selon leur sous-jacent :

- **Equity Swaps (Total Return Swap) :** Un Equity Swap est un contrat dans lequel deux parties conviennent d'échanger les rendements économiques d'une action ou d'un indice sans le détenir réellement.
    - Imaginons qu'un client hedge fund veuille une exposition à l'action Apple (AAPL) mais ne veuille pas un prêt massif à son bilan. Il achète un Equity Swap à votre banque d'investissement.
    - **La jambe action (la banque paie) :** La banque verse au client le rendement total d'AAPL (toute hausse du cours + dividendes versés).
    - **La jambe de financement (le client paie) :** Le client verse à la banque un taux d'intérêt variable (par ex. SOFR + 1,00 %) sur la valeur totale de l'opération.
    - Si l'action AAPL bondit de 5 %, la jambe action augmente. La banque doit alors 500 000 $ au client. Le système du client appelle votre banque pour 500 000 $ de **marge de variation**.
    - Si l'action AAPL s'effondre de 5 %, le contrat devient négatif pour le client. Le système de votre banque envoie automatiquement un **appel de marge de variation** exigeant 500 000 $ du hedge fund.
- **Interest Rate Swap (swap de taux d'intérêt) :** C'est le plus grand marché de dérivés au monde. Les parties l'utilisent pour échanger des **taux d'intérêt fixes** contre des **taux d'intérêt variables**.
    - Imaginons une société immobilière. Elle achète de grands terrains et immeubles et les loue. Pour cela, elle contracte de gros prêts auprès de banques. Elle choisit généralement des prêts à taux variable. Elle paie les intérêts avec l'argent des loyers, etc. Mais si les taux d'intérêt montent, les loyers, eux, n'augmentent généralement pas, et elle commence à perdre de l'argent.
    - Une société immobilière a un prêt hypothécaire à taux variable de 100 M$. Elle craint terriblement une hausse des taux d'intérêt. Elle utilise le produit IRS de votre banque pour échanger son taux variable contre un taux fixe sûr de 4,0 %.
- **Prepaid Forward (forward prépayé) :** Un forward est un accord par lequel A s'engage à vendre quelque chose à B à un prix convenu au jour 1, avec livraison à une date future précise.
    - Exemple : dans un an, tu t'engages à acheter et je m'engage à te vendre ma voiture pour 1 000. Nous sommes tous les deux obligés de le faire.
    - Un forward prépayé est un forward où le paiement a lieu au jour 1 et la livraison dans le futur.
    - Si la valeur de ce qui est vendu monte ou baisse, l'une des parties porte un risque de contrepartie. Pour s'en couvrir, on peut utiliser du collatéral.

## Récapitulatif :

En général, lorsqu'une banque « propose un produit dérivé », elle vend des **contrats de transfert de risque sur mesure**.

Le cadre fondamental de tout produit dérivé bancaire est :

1. **Le problème du client :** Il est exposé à une variable du monde réel qu'il ne peut pas contrôler (prix du pétrole, taux d'intérêt, chute des actions, krach des devises).
2. **Le produit de la banque :** Un contrat numérique qui verrouille cette variable ou agit comme une police d'assurance.
3. **La rémunération de la banque :** La banque prend ce risque en échange d'une commission initiale (une prime) ou d'une marge intégrée dans le prix (le spread).

---

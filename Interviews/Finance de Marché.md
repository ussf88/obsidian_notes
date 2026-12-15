# Offices 
## **Front Office (FO)**
rappoprt de l'aregtn , genere de revenu
Négociation, trading, gestion des positions et génération de revenus.

Traders · Sales · Structurers

## **Middle Office (MO)**

Contrôle des transactions, des risques et des résultats financiers.

Risk Analysts · Product Controllers

## **Back Office (BO)**

Traitement opérationnel et finalisation des transactions.

Settlement · Confirmation · Operations

- la FAR est une platforme  **Risk & P&L destinée au Front Office**,
- premitere fin collat produit des données pour une equipe de controle de risque middle office
# Vocab
## **1. P&L (Profit and Loss)**

**Définition :** le profit ou la perte généré par une transaction ou un portefeuille sur une période donnée.

**Exemple :** une banque achète 100 actions à 50 €. Le lendemain, leur prix passe à 55 €.

P&L = (55 − 50) × 100 = **+500 €**.

## **2. Pricing**

**Définition :** déterminer la valeur d'un instrument financier à partir de ses caractéristiques et des conditions du marché.

**Exemple :** un Pricing Engine utilise le spot price, la volatilité et la maturité pour déterminer qu'une option vaut actuellement 7 €.

## **3. Volatilité (Volatility)**

**Définition :** mesure le changement des variations du prix d'un actif.
## **4. Liquidité (Liquidity)**

**Définition :** la facilité avec laquelle un actif peut être acheté ou vendu rapidement sans affecter significativement son prix.
## **5. Hedging (Couverture)**

**Définition :** utiliser des instruments financiers pour réduire une exposition au risque.

**Exemple :** une compagnie aérienne achète une option pour se protéger contre une éventuelle augmentation du prix du carburant.

## **6. Bid, Ask et Spread**


Prix auquel tu peux acheter

- **Bid :**  prix proposé par un acheteur.
    
- **Ask :**  prix proposé par un vendeur.
    
- **Bid-Ask Spread :** différence entre le Ask et le Bid.
    
Un spread faible est généralement un signe de bonne liquidité.
## **Mark-to-Market (MtM)**

Valeur actuelle d'une position estimée à partir des conditions du marché.
# Sensi
- Une **sensibilité** mesure comment la valeur d'un instrument financier ou d'un portefeuille réagit à la variation d'un facteur de risque en conséravnt les autres constantes.
- Un facteur de risque (_Risk Factor_) est une variable dont l'évolution peut affecter la valorisation d'un instrument financier.
- example : Equity Price, FX Rate, Interest Rate, Credit Spread, Commodity Price, Volatility
- Un même instrument financier peut être exposé à plusieurs facteurs de risque et donc posséder plusieurs sensibilités.
## 1 - Valorisation :
- Le Pricing Engine détermine la valeur théorique d'un instrument financier en utilisant les caractéristiques du contrat et les données de marché.
- Maintenant, le trader veut savoir comment cette valeur de X € réagirait si l'un des paramètres changeait.

C'est précisément l'objectif du calcul des sensibilités.
## 3. Les Greeks (les grecques)
Les Greeks sont des indicateurs qui mesurent différentes sensibilités de la valorisation d'un instrument financier. Ils sont particulièrement utilisés pour les produits dérivés.
Il existe deux grandes notions :
- **Sensibilité de premier ordre :** mesure la vitesse de variation de la valorisation par rapport à un facteur.
- **Sensibilité de second ordre :** mesure comment cette vitesse évolue lorsque le facteur varie.
### **3.1. Delta (Δ)**

**Définition :** sensibilité de premier ordre de la valorisation par rapport à un facteur de risque, généralement le prix du sous-jacent dans le contexte des options. ( avec un peu du nuance sur le prix,ce « prix » peut être un cours d'action, un taux de change (FX) ou le cours d'une matière première )

| **Facteur de risque** | **Nom de la dérivée première (Greek / Sensibilité)** | **Précision**                                                                                                                                                             |
| --------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Equity Price**      | **Delta** (_Equity Delta_)                           | $\frac{\partial V}{\partial S}$ — le sous-jacent est une action.                                                                                                          |
| **FX Rate**           | **Delta** (_FX Delta_)                               | $\frac{\partial V}{\partial \text{FX}}$ — ici, le taux de change _est_ le prix du sous-jacent.                                                                            |
| **Commodity Price**   | **Delta** (_Commodity Delta_)                        | $\frac{\partial V}{\partial S}$ — le sous-jacent est une matière première.                                                                                                |
Le Delta n'est donc ni la variation du sous-jacent ni la variation de la valorisation. C'est le coefficient qui relie ces deux variations localement.
### **3.2. Gamma (Γ)**

**Définition :** sensibilité du Delta à une variation du même facteur de risque. C'est une sensibilité de second ordre de la valorisation.

Le Delta n'est pas constant. Il peut évoluer lorsque le prix du sous-jacent change

### **3.3. Vega**

**Définition :** sensibilité de la valo à une variation de la volatilité.
avec bump de la volatilié par 1% on a trouvé Vega = 0.25 => Cela signifie qu'une augmentation d'un point de volatilité entraîne approximativement une augmentation de 0,25 € de la valeur de l'option.
### **3.4. Theta (Θ)**

**Définition :** sensibilité de la valorisation au passage du temps
### **3.5. Rho (ρ)**

**Définition :** sensibilité de la valorisation à une variation des taux d'intérêt 

## **4. Qui décide de la valeur du choc ?**



### **Bump — Calcul d'une sensibilité**

Le moteur applique une petite variation technique pour mesurer la réaction de la valorisation.

La taille du bump est définie par les méthodologies de calcul, les quants, les équipes Risk ou la configuration du moteur. Certaines conventions sont définies par les régulateurs.

## 5 Pourquoi calculé les sensi 
- hedging coverture contre les risque eventuelles
- ne pas faire tourner le moteur de risque à chaque move de données de marché/indictauer de risque
- Les sensibilités peuvent être calculées au niveau du deal, puis agrégées à différents niveaux : Book, Desk, Business Line ou Groupe.

# P&l
## 1 les Bases
- Le P&L représente le profit ou la perte généré par un trade, une position ou un portefeuille sur une période donnée.
- Il peut être calculé sur différentes périodes :

	- **Daily P&L** : profit ou perte de la journée.
	    
	- **MTD (Month-to-Date)** : depuis le début du mois.
	    
	- **YTD (Year-to-Date)** : depuis le début de l'année.
	    
	- **Intraday P&L** : évolution du P&L au cours de la journée.
	
- Dans le cas le plus simple, on compare la valorisation (determiné par un pricing engine) d'une position entre deux dates.
- En pratique pour le calcul de P&l, il faut également prendre en compte :
	
	- Les nouvelles transactions.
	- Les Cash Flows : coupons, dividendes, primes, paiements d'intérêts, etc.

Une formule économique simplifiée plus générale est :

$$P\&L = MtM_J - MtM_{J-1} + CashFlows_{nets}$$

- Le P&L peut être calculé au niveau du deal, puis agrégé à différents niveaux de la hiérarchie bancaire (deal,protfeuille,gop,business line)
## 2. P&L Explain (P&L Attribution)
Le **P&L Explain** consiste à décomposer le P&L en différentes contributions afin d'identifier les causes des profits et des pertes.
Imaginons qu'un trader constate ce matin que son portefeuille a perdu 100 000 €.

Il souhaite savoir pourquoi :

- Est-ce à cause de la baisse des actions ?
    
- Est-ce à cause de la variation des taux d'intérêt ?
    
- Est-ce à cause de la volatilité ?
    
- Est-ce à cause des taux de change ?
    
- Est-ce à cause de nouvelles transactions ?
- 
### **Unexplained P&L**

C'est la partie du P&L que les méthodes d'explication n'ont pas réussi à attribuer à une cause identifiée.
$$P\&L_{unexplained} = P\&L  - P\&L_{explain}$$
-  **le P&L peut être calculé sans les sensibilités**, en comparant les valorisations et les flux financiers.

- En revanche, les sensibilités permettent notamment d'expliquer les variations du P&L liées au marché.
- on calcule le p&l explain par facteur de risque , pour avoir une contribution , 
- $$
\boxed{P\&L_{\text{facteur}} \approx \text{Sensibilité}_{J-1} \times \text{Variation}_{\text{facteur}}}
$$
# Fin Collat
## Qu'est-ce que le financement collatéralisé ?

- Le finance collateral consiste à preter de l'aregent  en fournissant des actifs en garantie appelé (collatéral) afin de réduire le risque du prêteur.
- Si la contrepartie fait défaut, le détenteur du collatéral peut le vendre ou le conserver pour 
- Le haircut, Un haircut est le pourcentage déduit de la valeur de marché du collatéral.
- la finance collateral couvre aussi les expositiosn dans different produit derivée , si le counterpartie te doit quand le marché bouge il doit deposé un collateral 
- type de produit de la finance collateral :
	- Rpeo :
		- Un repo est un produit de financement collatéralisé dans lequel une partie :
			1. vend des titres pour recevoir du cash ;
			2. s'engage à racheter les mêmes titres, ou des titres équivalents, plus tard ;
			3. les rachète pour un montant légèrement supérieur.
	- Securities Lending : l'emprunteur veut emprunter des titres, pas de l'argent.
	- Margin Lending :  une banque prête de l'argent à un client pour qu'il puisse acheter ou détenir des titres.
	- Dérives : ( les swaps comme interset rate swap ou total return swap)
		- initial margine : Échangée au jour 1 (début de l'opération).
		- variation margin : Échangée de manière récurrente, chaque jour.
	- CMV = amoritizng facteur * nominal * prix
	- Cash at risk = max(pret-cmv,0)
	- Haircut fourni par les backends
	- Holdign ratio = quantité detenue / Quantity en circulation dans le marché
- Stress Test : mesurer le Cash at Risk dans des conditions de marché dégradées pour des catrgoie de counterparties 
- Notre application catégorise les titres utilisés comme collatéraux, puis calcule l'impact d'un choc de prix de collateral Les équipes Risk récupèrent ensuite ces indicateurs pour les agréger au niveau des contreparties et calculer le stress test global.
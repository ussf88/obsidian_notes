# Offices 
## **Front Office (FO)**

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

- lever des fonds : Raising funds
- faire défaut : defaults => to not be able to pay due debt (either interest or og amount ) for a company
- 
- # funds : fond d'invistements : 
	-  Des investisseurs mettent leur capital en commun au lieu d'acheter et de gérer leurs actifs individuellement.
	- **Fonds d'investissement :** Pool de capitaux investi dans des actifs financiers (ex. : actions).
	- **Société de gestion :** Entité qui gère le fonds et alloue l'argent aux actifs financiers.
	- **Parts (shares / units) :** Représentent la quote-part de propriété de chaque investisseur dans le fonds (ex. : 1/3 du fonds dans l'exemple).![[Pasted image 20261125231841.png]]
	- ETF : un type particulier de fonds d'investissement : ses parts peuvent être achetées et vendues directement en Bourse, comme les actions d'une entreprise.
		- Indice boursier : formule ou concept qui mesure la performance d'un groupe d'actions. Ce n'est pas un titre financier (security), donc on ne peut pas l'acheter directement.

		- ETF : fonds coté en bourse qui matérialise cet indice en détenant les actions ou en répliquant leur performance, permettant de l'acheter ou de le vendre comme une action.
- # OTC
	- **OTC (Over-The-Counter)** : marché de gré à gré, sur lequel les parties négocient directement les caractéristiques du contrat.sans intérmidaire 

	- **Clearing House (chambre de compensation)** : organisme qui s'interpose entre l'acheteur et le vendeur d'un Future afin de gérer le risque de contrepartie.
	
	- La Bourse (le lieu de marché / _Exchange_) C'est la place de marché où les ordres d'achat et de vente se rencontrent :
		- **Rôle :** Mettre en relation les acheteurs et les vendeurs, fixer les règles du contrat (taille standardisée, cotation, horaires) et publier les prix en transparence (_order book_).
		- Ce qu'elle ne fait pas :Elle ne se porte pas garante du paiement ni de la livraison finale.
    
	- La Chambre de compensation (_Clearing House_ / CCP) C'est l'organisme qui intervient **après** la conclusion de l'ordre pour sécuriser la transaction :
		- **Rôle :** Elle s'interpose entre l'acheteur et le vendeur (**novation**) — elle devient l'acheteur pour le vendeur, et le vendeur pour l'acheteur.
	- **Mark-to-Market (MtM)** : valorisation d'une position selon les conditions actuelles du marché. Pour les Futures, les gains et pertes sont généralement réglés quotidiennement sur cette base.
		- pour un forward le mtm c'est le gain (ou perte) d'une pov position (long ou short) pour un moment donnée t < maturity 
		- le mtm se calcule à base de prix de forward ( dans le case du forward) , le forward price à un moment t c'est  **le prix du marché aujourd'hui pour acheter ou vendre l'actif à la date d'échéance future $T$**. ( le fowards qui se base sur le meme sous jacent que mon foward et qui ont le meme maturity que le mien , ajourd'hui il fixe quel prix de future , ce prix c'est le forward price) , 
		- $$\text{MtM}_{\text{short}} = -\text{MtM}_{\text{long}}$$
		- le payoff c'est le mtm à l'échance
- ## Prices
	- **Bid Price:** Highest price a buyer is willing to pay right now (e.g., **$99.95**).
	    
	- **Ask Price (Offer):** Lowest price a seller is willing to accept right now (e.g., **$100.05**).
	    
	- **Bid-Ask Spread:** The gap between them ($\text{Ask} - \text{Bid} = \$0.10$). Tight spread = high liquidity; wide spread = low liquidity.
	    
	- **Spot Price:** The current market price for immediate execution/settlement—usually represented by the **last traded price** or the **mid-price** ($\frac{\text{Bid} + \text{Ask}}{2} = \$100.00$) on the live feed.
	    
	- **Strike Price:** Completely separate from the order book—it is a hardcoded constant inside an option/derivative contract (e.g., **$105.00**) that the live **Spot Price** gets compared against.
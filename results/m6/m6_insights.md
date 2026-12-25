## M6 MoE routes by market topic

| topic        |     0 |     1 |     2 |     3 |
|:-------------|------:|------:|------:|------:|
| crypto       | 0.237 | 0.281 | 0.208 | 0.274 |
| india_stocks | 0.26  | 0.26  | 0.252 | 0.228 |
| other        | 0.155 | 0.328 | 0.188 | 0.328 |
| us_stocks    | 0.313 | 0.233 | 0.294 | 0.16  |

Mean soft gate weight:

| topic        |     0 |     1 |     2 |     3 |
|:-------------|------:|------:|------:|------:|
| crypto       | 0.261 | 0.153 | 0.17  | 0.416 |
| india_stocks | 0.346 | 0.149 | 0.169 | 0.336 |
| other        | 0.179 | 0.134 | 0.144 | 0.543 |
| us_stocks    | 0.387 | 0.164 | 0.23  | 0.219 |

## M6 error analysis (test split)

- errors: 150 / 333 (accuracy 0.550)
- sarcasm-hint tweets among errors: 5
- top confusion pairs: {'positive->negative': 35, 'negative->neutral': 29, 'negative->positive': 27, 'positive->neutral': 24, 'neutral->negative': 18, 'neutral->positive': 17}

| true     | pred     |   confidence | topic     | text                                                                                                                                                                                 |
|:---------|:---------|-------------:|:----------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| negative | positive |       0.9999 | crypto    | Don__ be afraid to #sell and buy back in at a lower price. There are few companies that are #buy and hold forever. Especially if they don__ pay a #dividend. #investing #stockmarket |
| negative | positive |       0.9995 | crypto    | Dear Hedgies, I would like to inform you, if you haven__ figured it out by now, there is no way out. We are not selling. We will not go away. You cannot win!  Sincerely  The Apes   |
| positive | negative |       0.8908 | crypto    | What's your investing principles? I had half of my portfolio ready to sell this morning to prepare for "the fall". I canceled the sale 5 minutes before market opened because I reme |
| positive | negative |       0.705  | other     | My portfolio is redder than my ex's red flags pls #stockmarketcrash                                                                                                                  |
| negative | positive |       0.6265 | other     | In bull markets, it is easy to forget that this game is ultimately won by the living. When you__e dead, nothing good can happen. Death is forever.  #HappyMonday #bearmarket         |
| neutral  | positive |       1      | us_stocks | La liquidation boursiÃ¨re s__st approfondie lundi 13 juin, le S&amp;P 500 entrant dans un marchÃ© baissier, les investisseurs Ã©tant toujours inquiets suite _ la publication le 10  |
| positive | neutral  |       1      | other     | Intrday + Positional Call:  Buy  Hero Motocorp 2280 April CE @ 87.2  SL : Own  Target : 100  #stockmarkets #StocksToBuy #stockmarketcrash #StockMarketindia                          |
| positive | neutral  |       1      | crypto    | New definition of generational wealth: It will take a few generations to make it all back #crypto #nfts #trading #bearmarket #Cryptocrash                                            |
| positive | negative |       1      | us_stocks | There is a desperation in everywhere to prove that there is not gonna be a Recession. Things like this never end well. #recession #stockmarketcrash #inflation                       |
| negative | positive |       1      | other     | what #cryptocurrencies will you be picking up in this #bearmarket DON'T MISS THIS OPPORTUNITY OF A LIFE TIME!                                                                        |
| negative | neutral  |       1      | crypto    | Creen que en este mercado de "efecto crisis" #bearmarket l a cotizaciÃ³n del token #ETH llegue a estar por debajo de los 1.000$___  #Ethereum                                        |
| positive | negative |       0.9999 | crypto    | Ive entered nft market in november 2021 i have hit only L__ no gains.  No success no profits only losses.  Im still here being bullish cause the L__ came from fomos.  DYOR AND have |
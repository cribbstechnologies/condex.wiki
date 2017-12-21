Condex is a console based cryptocurrency Index Fund Manager centered around [Bittrex](https://www.bittrex.com). It is designed to easily manage the allocation and re-balancing of your index fund.

The application consists of Python-based API integration with Bittrex and a celery job to handle scheduled tasks.

You can choose any number of cryptocurrencies that Bittrex supports to include in your index and assign a portfolio percentage to it. Condex will automatically sell coins that grow past their set percentage and reinvest the profits into coins that are under their set percentage.

## So where's the rub?
The downside to using Condex is that you cannot use Bittrex to trade any of the currencies that are in the index fund or things will go sideways very quickly.

## Feed me, Seymour
You can deposit funds to your Bittrex wallet using any of the currencies that your index is managing. It'll re-balance them next time it runs after your deposit is available.
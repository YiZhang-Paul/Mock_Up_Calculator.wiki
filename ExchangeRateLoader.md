Namespace: WebContentClassLibrary  
Implements: [IExchangeRateLoader ](IExchangeRateLoader )

Description: Exchange rate loader.

**Constructors** | Usage
:- | :-
ExchangeRateLoader(string) | Initializes an instance of ExchangeRateLoader class with specified API endpoint

**Properties** | Usage
:- | :-
Base\<string> | base currency used for exchange rate
Rates\<IEnumerable<Tuple<string, decimal>>> | currency exchange rates based on base currency

**Methods** | Usage
:- | :-
Load(string, string[]) | load currency exchange rate
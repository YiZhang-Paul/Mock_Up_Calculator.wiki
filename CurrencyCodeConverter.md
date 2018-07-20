Namespace: ConverterClassLibrary  
Implements: [ICurrencyCodeConverter](ICurrencyCodeConverter)

Description: Provides mappings between ISO three-letter currency codes (e.g. CAD, USD) to ISO two-letter country codes (e.g US, CA, CN).

**Constructors** | Usage
:- | :-
[CurrencyCodeConverter(string)](CurrencyCodeConverter(string)) | Initializes an instance of CurrencyCodeConverter class with specified file path to country code records

**Methods** | Usage
:- | :-
[ToCurrencyCode(string)](ToCurrencyCode(string)) | convert from country code to currency code
[ToCountryCode(string)](ToCountryCode(string)) | convert from currency code to list of country codes
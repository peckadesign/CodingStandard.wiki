1. V composer.json nastavit balíček `pd/coding-standard` na požadovanou verzi 
2. Updatovat composer závisloti pomocí `composer update pd/conding-standard --dev`
3. Spustit `vendor/bin/phpcs {složky určené pro kontrolu oddělené mezerou včetně lomítka} --standard=vendor/pd/coding-standard/src/PeckaCodingStandard/ruleset.xml`
   - V konzoli se objeví případné chyby/nedostatky, které daná verze kontroluje
4. Část chyb lze obvyle odstanit pomocí `vendor/bin/phpcbf {složky určené pro kontrolu oddělené mezerou} --standard=vendor/pd/coding-standard/src/PeckaCodingStandard/ruleset.xml`
5. Znovu spustit první příkaz a zbytek chyb opravit ručně
6. Hotovo! Zbývá vytvořit PR a předat na review :)
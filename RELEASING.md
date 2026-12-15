# Publicando uma nova versão

O módulo é distribuído pelo [Packagist](https://packagist.org/packages/olist/envios-magento2) como `olist/envios-magento2`. As versões vêm das **tags do git**: o `composer.json` não tem o campo `version`, e o Packagist registra automaticamente cada tag enviada ao GitHub.

> ⚠️ Depois que o Packagist registra uma versão, ela fica disponível para todos os sellers. Não reaproveite nem mova tags: se algo der errado, publique uma nova versão com a correção.

## Escolhendo o número da versão

Seguimos o [versionamento semântico](https://semver.org/lang/pt-BR/) (`MAJOR.MINOR.PATCH`):

| Tipo de mudança | Exemplo | Versão |
|---|---|---|
| Correção de bug compatível | ajuste no cálculo de peso | `v1.0.1` → `v1.0.2` |
| Funcionalidade nova compatível | novo campo de configuração no admin | `v1.0.1` → `v1.1.0` |
| Mudança incompatível | remover um campo de configuração, mudar a versão mínima do PHP ou do Magento | `v1.0.1` → `v2.0.0` |

## Passo a passo

1. **Garanta que tudo o que vai na versão já foi mergeado na `main`.**

2. **Atualize a `main` local e rode os testes:**

   ```bash
   git checkout main
   git pull
   make test
   ```

3. **Crie a tag no último commit da `main` e envie para o GitHub:**

   ```bash
   git tag v1.2.0
   git push origin v1.2.0
   ```

4. **Crie o GitHub Release** com as notas geradas a partir dos PRs:

   ```bash
   gh release create v1.2.0 --generate-notes
   ```

   Revise as notas e destaque o que muda para o seller (configurações novas, mudanças de comportamento).

5. **Confira no Packagist** se a nova versão apareceu em https://packagist.org/packages/olist/envios-magento2. Costuma levar poucos minutos.

> **Não altere o `setup_version` em `etc/module.xml` a cada release.** Ele só controla os scripts legados de instalação e atualização do banco, que o módulo não usa. Se o número mudar, o Magento bloqueia a loja com *"Please upgrade your database"* até o `setup:upgrade` ser executado, e um seller que esquecer esse comando fica com a loja fora do ar.

## Atualizando uma loja

Comandos que o seller (ou o suporte) roda para atualizar o módulo:

```bash
php bin/magento maintenance:enable
composer update olist/envios-magento2
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy
php bin/magento cache:clean
php bin/magento maintenance:disable
```

- O modo de manutenção evita que os compradores vejam erros enquanto o código gerado é recriado.
- O `setup:static-content:deploy` só é necessário em lojas em modo de produção: o `setup:upgrade` apaga os arquivos estáticos (CSS/JS), que nesse modo não são recriados automaticamente. Sem idioma informado, o comando gera os arquivos de todos os idiomas usados pela loja.

## Checklist

- [ ] PRs da versão mergeados na `main`
- [ ] `make test` passando na `main`
- [ ] Tag `vX.Y.Z` criada e enviada
- [ ] GitHub Release criado com as notas revisadas
- [ ] Versão visível no Packagist

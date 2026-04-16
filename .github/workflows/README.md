# Desafio de variaveis e escopos #

**Por que a Secret aparece no log como *** e a variável aparece normalmente?**

O GitHub Actions possui um mecanismo de segurança que identifica e substitui o valor de Secrets por asteriscos nos logs de execução. Isso ocorre porque Secrets são destinados a dados sensíveis (chaves de API, senhas), enquanto Variables (Vars) são destinadas a configurações de texto aberto que não oferecem risco de segurança se expostas.

**O Job deploy_app consegue ler a variável BUILD_VERSION criada no Job build_app? Por quê?**

 Não. Por padrão, os Jobs no GitHub Actions são executados em ambientes isolados e máquinas virtuais (runners) distintas. Como o escopo das variáveis de ambiente é limitado ao processo do Job onde foram declaradas, os dados são perdidos assim que o Job termina, a menos que sejam compartilhados via Outputs ou Artifacts.
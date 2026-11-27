# UC59 – Atualizar o aplicativo Android

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF19 – Inicializar Sistema.

Para maiores informações sobre o requisito, consulte o [RF19](RF19).

## Atores
Visitante

## Pré-condição
APK Android de release instalado (não Expo Go, não desenvolvimento, não iOS). Servidor com APP_ANDROID_VERSION, APP_ANDROID_VERSION_CODE e APP_ANDROID_DOWNLOAD_URL válidos e versionCode maior que o instalado. Não exige sessão: a consulta é feita ao abrir o aplicativo, com ou sem sessão iniciada.

## Pós-condição
A janela "Nova versão disponível" é exibida. "Atualizar" abre a página da build no Expo no navegador e "Agora não" fecha a janela. Sem versão mais nova, 204, resposta inválida ou falha na consulta, nenhum aviso é exibido e nada é alterado no servidor.

Voltar para [Casos de Uso](Casos-de-Uso).

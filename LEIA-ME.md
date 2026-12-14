# Hora Visual – Agenda (Android 8.1 ou mais novo)

## Obter o APK assinado (Hora_Visual_Agenda.apk)
1. Crie um repositório no GitHub e envie todo o conteúdo desta pasta (inclusive `.github`).
2. Aba **Actions** > **Gerar APK** > **Run workflow**. Em uns 5 minutos baixe o artefato **Hora_Visual_Agenda** (o arquivo `Hora_Visual_Agenda.apk`).
   (Alternativa: Android Studio > Build > Generate Signed App Bundle or APK, usando `app/hora_visual.jks`, senha `horavisual`, alias `hora_visual`.)

## Instalar
1. Copie o APK para o celular e toque nele.
2. Se pedir, permita "Instalar apps desconhecidos" para o app que abriu o arquivo.
3. Ao abrir, toque em "Permitir" para notificações. No Android 14 ou mais novo, ative também as notificações em tela cheia quando o aviso laranja aparecer.

## Se o alarme não tocar
Alguns celulares (Xiaomi, Samsung, etc.) limitam apps em segundo plano. Nas configurações do app, deixe a bateria em "Sem restrições".

A chave de assinatura está no projeto para facilitar atualizações; para publicar na Play Store, gere uma chave própria.

---
title: Adicionar certificados SSL
description: Saiba como adicionar certificados SSL para proteger seus subdomínios.
feature: Control Panel
jira: KT-4219
thumbnail: 31317.jpg
doc-type: feature video
activity: use
team: PM
role: Admin
level: Experienced
exl-id: 7937499a-8267-4ce6-a93c-65c0c5e4e582
TQID: 'https://experienceleague.adobe.com/0bt8fHWusGHKrXc-ireqA25Eo75SA2pCj9MhADcHBxA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: e4a8e51ee4016895090eb90d528d0a2707fd0225
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 95%
---
# Adicionar certificados SSL

O [!UICONTROL Painel de controle] do Adobe Campaign permite adicionar certificados SSL para proteger seus subdomínios.

## Acesso ao gerenciamento de subdomínio do Painel de controle

Para acessar o gerenciamento de subdomínio no Painel de controle, acesse:

* [Página inicial da Experience Cloud](https://experience.adobe.com/#/home) > Seletor de soluções: **[!DNL Campaign]** > Cartão **[!UICONTROL Painel de Controle]** > Cartão **[!UICONTROL Subdomínios e Certificados]**

  ou
* Diretamente do URL: [https://experience.adobe.com/#/controlpanel/domain](https://experience.adobe.com/#/controlpanel/domain)

## Etapas para adicionar certificados SSL

A adição de certificados SSL requer três etapas:

### &#x200B;1. Gerar solicitações de assinatura de certificado

A Solicitação de assinatura de certificado (CSR) é necessária para a compra de um certificado SSL. Ele deve ser gerado para a instância e os subdomínios que você pretende proteger.

O vídeo abaixo descreve como gerar uma Solicitação de assinatura de certificado no Painel de controle.

>[!VIDEO](https://video.tv.adobe.com/v/36145?captions=por_br&learn=on){transcript=true}

*Gerar solicitações de assinatura de certificado (02:36 min)*

>[!NOTE]
>
>Foram feitos vários aprimoramentos no processo de geração de CSR:
>
>* Ao gerar uma CSR, agora você pode selecionar um dos subdomínios incluídos como o Nome comum.
>* Agora você pode copiar o resumo da CSR antes de gerá-la.
>* Depois que uma CSR é gerada, você pode baixá-la novamente nos logs do trabalho. Esse recurso não se aplica a certificados gerados antes desta versão.
>
>![Baixar CSR](/help/assets/download-csr.gif)
>
>Consulte a [documentação do produto](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/renew-ssl/renewing-subdomain-certificate.html?lang=pt-BR) para saber mais.
>

### &#x200B;2. Comprar certificado SSL

Após obter o CSR, será necessário comprar o certificado SSL de uma autoridade de certificação aprovada pela sua organização.

### &#x200B;3. Instalar os certificados SSL

Após obter o certificado SSL, será necessário instalá-lo para os subdomínios que você pretende proteger.

O vídeo abaixo explica como instalar certificados SSL no [!UICONTROL Painel de controle].

>[!VIDEO](https://video.tv.adobe.com/v/36144?captions=por_br&learn=on){transcript=true}

*Instalar Certificados SSL (01:25 min)*



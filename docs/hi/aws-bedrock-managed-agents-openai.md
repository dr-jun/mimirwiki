---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS द्वारा OpenAI के Codex एजेंट लूप का संचालन (पूर्वावलोकन)"
canonical_url: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
language: hi
page_class: entity
revision_sha256: b6045a1e3b55ad404231dbd6d8b2e2dcdbd182a0286dbf930efee5f789100e93
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) 28 दिसंबर 2026 को लॉन्च की गई एक पूर्वावलोकन AWS सेवा है, जो पूर्वावलोकन के दौरान बिना किसी अलग BMA शुल्क के OpenAI का Codex एजेंट लूप चलाती है। ग्राहक केवल Bedrock पर OpenAI मॉडल अनुमान (model inference) और उनके एजेंटों द्वारा उपयोग किए जाने वाले AWS संसाधनों के लिए भुगतान करते हैं। वार्तालाप की स्थिति और मॉडल कॉल Amazon Bedrock के भीतर रहते हैं, जबकि कमांड और टूल ग्राहक द्वारा नियंत्रित कंप्यूट वातावरण पर निष्पादित होते हैं। डेवलपर OpenAI API कुंजी के बजाय AWS IAM क्रेडेंशियल और SigV4 साइनिंग से प्रमाणित करते हैं।

Amazon Bedrock Managed Agents for OpenAI (BMA) एक AWS क्लाउड सेवा है जिसे 28 दिसंबर 2026 को पूर्वावलोकन (preview) में लॉन्च किया गया था, और यह Amazon Bedrock पर OpenAI-संचालित AI एजेंट चलाती है। एक AI एजेंट वह प्रोग्राम है जो अपना अगला कदम स्वयं तय करता है और कार्य पूरा होने तक एक चक्र (agent loop) में टूल चलाता रहता है।

**अन्य नाम:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## मुख्य तथ्य

- **लॉन्च और स्थिति:** AWS द्वारा 28 दिसंबर 2026 को पूर्वावलोकन में जारी किया गया [1]
- **प्रबंधित इंजन:** OpenAI Agents API पथों के माध्यम से OpenAI का Codex एजेंट लूप चलाता है [1]
- **पूर्वावलोकन मूल्य निर्धारण:** कोई अतिरिक्त BMA शुल्क नहीं; केवल OpenAI मॉडल उपयोग और AWS संसाधनों के लिए भुगतान करें [2]
- **प्रमाणीकरण:** AWS IAM भूमिकाएं और SigV4 साइनिंग; किसी OpenAI API कुंजी की आवश्यकता नहीं [2]
- **समर्थित क्षेत्र (Regions):** us-east-1, us-east-2, us-west-2, और ap-south-1 (मुंबई) [2]
- **पूर्वावलोकन पृथक्करण सीमा:** एक ही AWS खाते और क्षेत्र के भीतर प्रति-उपयोगकर्ता पृथक्करण (per-user isolation) नहीं है [4]

## बुनियादी जानकारी

- **सेवा का नाम:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **प्रदाता:** OpenAI के तृतीय-पक्ष मॉडल और हार्नेस (harness) के साथ Amazon Web Services (AWS) [2]
- **रिलीज की स्थिति:** पूर्वावलोकन (28 दिसंबर 2026 को लॉन्च किया गया) [1]
- **एजेंट हार्नेस:** OpenAI Codex एजेंट लूप [1]
- **API प्रारूप:** /openai/v1/ के अंतर्गत OpenAI Agents API [2]
- **प्रमाणीकरण:** AWS IAM क्रेडेंशियल और Signature Version 4 (SigV4) [2]
- **पूर्वावलोकन क्षेत्र:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **पूर्वावलोकन शुल्क:** कोई अतिरिक्त BMA शुल्क नहीं; मानक Bedrock मॉडल और AWS संसाधन शुल्क [2]
- **OpenAI के साथ डेटा साझाकरण:** कोई नहीं; OpenAI मॉडल Amazon Bedrock के भीतर चलते हैं [4]
- **सत्र विलोपन:** हटाने पर तुरंत अप्राप्य; 31 दिनों के भीतर पूर्ण रूप से मिटाया जाता है [4]
- **स्व-होस्टेड आवश्यकता:** codex 0.154.0 या बाद का संस्करण (exec server) [3]
- **संदर्भ रिपॉजिटरी:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Amazon Bedrock Managed Agents for OpenAI क्या काम करता है

Amazon Bedrock Managed Agents for OpenAI (BMA) एक क्लाउड सेवा है जिसे AWS ने 28 दिसंबर 2026 को पूर्वावलोकन में पेश किया था।[1] यह OpenAI मॉडल पर बने AI एजेंट चलाती है, जिससे टीमों को अपना स्वयं का एजेंट लूप लिखने या वार्तालापों को खुद संग्रहीत करने की आवश्यकता नहीं होती है।[1][2]

BMA, /openai/v1/ के अंतर्गत OpenAI के Agents API पर आधारित एंडपॉइंट के पीछे OpenAI का Codex हार्नेस चलाता है।[1][2] AWS के नमूना कार्यप्रवाह में, एक वित्त एजेंट 400 मॉनिटर आर्म के लिए $16,000 के खरीद आदेश के विरुद्ध $18,400 के आपूर्तिकर्ता चालान की जांच करता है।[1] जब एजेंट $2,400 के अधिक शुल्क का पता लगाता है, तो वह भुगतान पर रोक लगा देता है और कर्मचारियों को सूचित करता है।[1] AWS, openai-on-aws/bedrock-managed-agents GitHub रिपॉजिटरी में कार्यशील संदर्भ टेम्पलेट और उदाहरण भी प्रकाशित करता है।[2][5]

दो अन्य Bedrock सेवाओं के नाम भी इससे मिलते-जुलते हैं। Claude Managed Agents for Amazon Bedrock, जो 1 दिसंबर 2026 से पूर्वावलोकन में है, Anthropic के Claude मॉडल चलाता है।[6][8] Amazon Bedrock AgentCore एजेंट के कमांड चला सकता है और उसके टूल को जोड़ सकता है।[1][2]

## BMA के भीतर AWS द्वारा प्रबंधित क्षमताएं

AWS, Amazon Bedrock पर एजेंट लूप, मॉडल कॉल और सत्र इतिहास का संचालन करता है ताकि ग्राहक अनुप्रयोग टूल और व्यावसायिक नियमों पर ध्यान केंद्रित कर सकें।[1][2] नीचे दी गई तालिका उन छह मुख्य कार्यों को सूचीबद्ध करती है जिन्हें AWS, BMA के भीतर प्रबंधित करता है।[1]

| क्षमता | BMA क्या संभालता है |
| --- | --- |
| एजेंट लूप | मॉडल को कॉल करता है, अनुरोधित टूल चलाता है, और कार्य समाप्त होने तक परिणाम वापस भेजता है |
| सत्र भंडारण | वार्तालाप इतिहास को सहेजता है ताकि काम रुक सके और घंटों या दिनों बाद फिर से शुरू हो सके |
| संदर्भ संपीड़न (Context compaction) | मॉडल की संदर्भ सीमा (context window) के भीतर रहने के लिए बढ़ते वार्तालापों को संक्षिप्त करता है |
| उप-एजेंट समन्वय (Subagent orchestration) | सक्षम होने पर स्वतंत्र कार्यों को समानांतर उप-एजेंटों में विभाजित करता है |
| टूल समन्वय | टूल कॉल को ग्राहक कंप्यूट, MCP सर्वर या AgentCore Gateway पर रूट करता है |
| संचालन नियंत्रण (Steering) | बारी के बीच में नए उपयोगकर्ता निर्देश स्वीकार करता है या सक्रिय रन को रद्द करता है |

टीमें या तो BMA में पुन: प्रयोज्य एजेंट कॉन्फ़िगरेशन सहेज सकती हैं या सत्र खोलते समय इनलाइन एजेंट परिभाषित कर सकती हैं।[2] कौशल (skills) कहे जाने वाले पुन: प्रयोज्य निर्देश और Model Context Protocol (MCP) टूल सर्वर भी प्रत्येक एजेंट के साथ जोड़े जा सकते हैं।[1][2]

## कमांड और टूल चलाने के तीन विकल्प

BMA मॉडल और एजेंट लूप चलाता है।[2] कमांड और स्थानीय टूल ग्राहक के अपने AWS खाते में या ग्राहक द्वारा नियंत्रित मशीन पर चलते हैं।[2] ग्राहक तीन विकल्पों में से एक चुनते हैं।[1][2]

| विकल्प | आप क्या तैयार करते हैं | सबसे उपयुक्त |
| --- | --- | --- |
| कोई नहीं (None) | कोई अतिरिक्त कंप्यूट सेटअप नहीं | केवल वार्तालाप वाले कार्य या केवल रिमोट टूल |
| स्व-होस्टेड (Self-hosted) | मशीन, कार्यक्षेत्र, नेटवर्क, और Codex exec server | मौजूदा डेवलपर मशीनों या कंटेनरों का उपयोग करने वाली टीमें |
| AgentCore Runtime | exec server चलाने वाला AgentCore Runtime कंटेनर | अपने स्वयं के खाते में AWS-प्रबंधित कंप्यूट चाहने वाली टीमें |

स्व-होस्टेड मशीन या कंटेनर का उपयोग करते समय, ग्राहकों को codex संस्करण 0.154.0 या उसके बाद के संस्करण की आवश्यकता होती है, जो codex exec-server कनेक्टर प्रदान करता है।[3] exec server, BMA के लिए एक आउटबाउंड कनेक्शन खोलता है और सेवा से कोई इनबाउंड कनेक्शन स्वीकार नहीं करता है।[2]

## सुरक्षा, डेटा स्थानीयता, और पूर्वावलोकन पहुंच सीमाएं

अनुप्रयोग OpenAI API कुंजी के बजाय AWS IAM भूमिका क्रेडेंशियल और Signature Version 4 (SigV4) साइनिंग के साथ BMA में प्रमाणित होते हैं।[1][2] चूंकि AWS, Amazon Bedrock के भीतर OpenAI मॉडल होस्ट करता है, इसलिए BMA कोई भी सत्र डेटा या प्रॉम्प्ट OpenAI को नहीं भेजता है।[4]

जब तक ग्राहक सत्र को हटा नहीं देता, BMA वार्तालाप आइटम और ईवेंट को सत्र के AWS क्षेत्र के भीतर संग्रहीत अवस्था में एन्क्रिप्ट (encrypted at rest) करके रखता है।[4] AWS डिफ़ॉल्ट रूप से AWS-स्वामित्व वाली कुंजी के साथ संग्रहीत रिकॉर्ड को एन्क्रिप्ट करता है और खातों को इसके बजाय ग्राहक-प्रबंधित AWS KMS कुंजी प्रदान करने की सुविधा देता है।[1][4] किसी सत्र को हटाने से उस तक पहुंच तुरंत अवरुद्ध हो जाती है, जबकि पूर्ण विलोपन 28 दिनों में शुरू होता है और 31 दिनों के भीतर समाप्त हो जाता है।[4] AWS CloudTrail स्वचालित रूप से BMA प्रबंधन API कॉल रिकॉर्ड करता है, जबकि सत्र डेटा ईवेंट को लॉग करने के लिए एक उन्नत ईवेंट चयनकर्ता (advanced event selector) की आवश्यकता होती है और इस पर अलग से CloudTrail डेटा-ईवेंट शुल्क लगता है।[1][4]

पूर्वावलोकन की एक महत्वपूर्ण सीमा है: BMA एक खाते और क्षेत्र के भीतर उपयोगकर्ताओं को अलग नहीं करता है।[4] वहां BMA सत्रों और एजेंटों के लिए IAM अनुमति रखने वाला कोई भी व्यक्ति हर सत्र और सहेजे गए एजेंट को देख सकता है, उपयोग कर सकता है और हटा सकता है, जिनमें अन्य लोगों द्वारा बनाए गए सत्र और एजेंट भी शामिल हैं।[4]

## मूल्य निर्धारण, समर्थित क्षेत्र, और पूर्वापेक्षाएं

पूर्वावलोकन के दौरान, AWS स्वयं BMA के लिए कोई अतिरिक्त शुल्क नहीं लेता है।[2] ग्राहक OpenAI मॉडल अनुमान के लिए मानक Amazon Bedrock दरों का भुगतान करते हैं।[2][7] खाते उन AWS संसाधनों के लिए भी भुगतान करते हैं जिनका उपयोग उनके एजेंट करते हैं, जिनमें AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs, और नेटवर्किंग शामिल हैं।[2] AWS का कहना है कि सामान्य उपलब्धता (general availability) के समय BMA मूल्य निर्धारण में बदलाव हो सकता है।[2]

AWS चार क्षेत्रों में BMA पूर्वावलोकन प्रदान करता है:[2]

- US East (उत्तरी वर्जीनिया, us-east-1)[2]
- US East (ओहायो, us-east-2)[2]
- US West (ओरेगन, us-west-2)[2]
- Asia Pacific (मुंबई, ap-south-1)[2]

Asia Pacific (सियोल) क्षेत्र पूर्वावलोकन क्षेत्र सूची में नहीं है।[2] शुरुआत करने के लिए समर्थित क्षेत्र में एक AWS खाता, OpenAI मॉडल तक Bedrock पहुंच, और दो IAM भूमिकाओं की आवश्यकता होती है।[1][3] ग्राहक भूगोल-उपसर्ग वाले अनुमान प्रोफ़ाइल ID (inference profile ID) के साथ मॉडल का नाम निर्दिष्ट करते हैं, जैसे us.openai.gpt-5.4 (केवल US) या global.openai.gpt-5.6-luna (कोई भी व्यावसायिक क्षेत्र)।[1][3] मुंबई क्षेत्र में, BMA केवल global और in अनुमान प्रोफ़ाइल उपसर्ग स्वीकार करता है।[3]

## अक्सर पूछे जाने वाले प्रश्न

### Amazon Bedrock Managed Agents for OpenAI क्या है?

Amazon Bedrock Managed Agents for OpenAI (BMA) 28 दिसंबर 2026 को लॉन्च की गई एक AWS पूर्वावलोकन सेवा है, जो Amazon Bedrock पर OpenAI का Codex एजेंट लूप चलाती है। AWS वार्तालाप भंडारण, टूल रूटिंग और मॉडल कॉल का प्रबंधन करता है, जबकि कमांड ग्राहक द्वारा नियंत्रित कंप्यूट में चलते हैं। [1][2]

### Amazon Bedrock Managed Agents for OpenAI की लागत कितनी है?

AWS पूर्वावलोकन अवधि के दौरान BMA के लिए कोई अलग शुल्क नहीं लेता है। ग्राहक Amazon Bedrock मूल्य निर्धारण पर OpenAI मॉडल उपयोग के साथ-साथ AgentCore Runtime, S3, CloudWatch Logs, और नेटवर्किंग जैसे AWS संसाधनों के लिए भुगतान करते हैं। AWS उल्लेख करता है कि सामान्य उपलब्धता पर BMA मूल्य निर्धारण बदल सकता है। [2][7]

### क्या मुझे Amazon Bedrock Managed Agents का उपयोग करने के लिए OpenAI API कुंजी की आवश्यकता है?

नहीं, डेवलपरों को BMA का उपयोग करने के लिए OpenAI API कुंजी की आवश्यकता नहीं है। अनुप्रयोग AWS IAM भूमिका क्रेडेंशियल और SigV4 के साथ अनुरोधों पर हस्ताक्षर करते हैं, और AWS बिना OpenAI के साथ सत्र डेटा साझा किए Amazon Bedrock के भीतर OpenAI मॉडल चलाता है। [2][4]

### Amazon Bedrock Managed Agents कमांड और टूल कहां चलाता है?

कमांड और स्थानीय टूल ग्राहक द्वारा नियंत्रित निष्पादन वातावरण में Bedrock के प्रबंधित लूप के बाहर चलते हैं। टीमें केवल-रिमोट कार्यों के लिए बिना किसी स्थानीय वातावरण का विकल्प, codex 0.154.0 या उसके बाद का संस्करण चलाने वाली स्व-होस्टेड मशीन, या Amazon Bedrock AgentCore Runtime कंटेनर चुन सकती हैं। [1][2][3]

### क्या Amazon Bedrock Managed Agents for OpenAI सामान्य रूप से उपलब्ध है?

नहीं, दिसंबर 2026 तक BMA सामान्य उपलब्धता के बजाय पूर्वावलोकन में है। AWS चार क्षेत्रों में पूर्वावलोकन प्रदान करता है: US East (उत्तरी वर्जीनिया, us-east-1), US East (ओहायो, us-east-2), US West (ओरेगन, us-west-2), और Asia Pacific (मुंबई, ap-south-1), और इसमें सियोल सूचीबद्ध नहीं है। [1][2]

### Bedrock Managed Agents for OpenAI, Bedrock पर मौजूद Claude Managed Agents से किस प्रकार भिन्न है?

Amazon Bedrock Managed Agents for OpenAI, OpenAI के Codex एजेंट लूप के साथ OpenAI मॉडल चलाता है। Claude Managed Agents for Amazon Bedrock, जो 1 दिसंबर 2026 से पूर्वावलोकन में है, Anthropic के Claude मॉडल चलाता है। [1][6][8]

## उद्धृत करने योग्य वाक्य

- AWS ने 28 दिसंबर 2026 को पूर्वावलोकन में Amazon Bedrock Managed Agents for OpenAI (BMA) लॉन्च किया, जो Amazon Bedrock पर OpenAI का Codex एजेंट लूप चलाता है। [1]
- BMA, /openai/v1/ के अंतर्गत OpenAI के Agents API का अनुसरण करने वाले एंडपॉइंट उपलब्ध कराता है और OpenAI API कुंजी के बजाय AWS IAM और SigV4 के साथ कॉल प्रमाणित करता है। [2]
- AWS पूर्वावलोकन के दौरान कोई अलग BMA शुल्क नहीं लेता है, और ग्राहकों को केवल Bedrock पर OpenAI मॉडल अनुमान तथा AgentCore Runtime, ECR, S3, CloudWatch Logs, और नेटवर्किंग जैसे AWS संसाधनों के लिए बिल करता है। [2][7]
- BMA पूर्वावलोकन चार AWS क्षेत्रों में उपलब्ध है: us-east-1, us-east-2, us-west-2, और ap-south-1 (मुंबई)। [2]
- BMA वार्तालाप डेटा को OpenAI को भेजे बिना सत्र के AWS क्षेत्र में एन्क्रिप्टेड रखता है, हटाए गए सत्रों को तुरंत अप्राप्य बनाता है, और 31 दिनों के भीतर विलोपन पूरा करता है। [4]
- पूर्वावलोकन में, BMA में प्रति-उपयोगकर्ता पृथक्करण नहीं है, जिसका अर्थ है कि एक ही खाते और क्षेत्र में BMA सत्रों और एजेंटों तक IAM पहुंच रखने वाला कोई भी व्यक्ति उन सभी को देख सकता है, उपयोग कर सकता है और हटा सकता है। [4]
- BMA को भूगोल-उपसर्ग वाले अनुमान प्रोफ़ाइल ID की आवश्यकता होती है (जिसमें मुंबई केवल global. और in. उपसर्ग स्वीकार करता है) और स्व-होस्टेड निष्पादन वातावरण के लिए codex 0.154.0 या बाद के संस्करण की आवश्यकता होती है। [3]

## समयरेखा

- 2026-12-01: AWS ने Anthropic के Claude मॉडल के लिए एक समान सेवा, Claude Managed Agents for Amazon Bedrock के पूर्वावलोकन की घोषणा की। [8]
- 2026-12-28: AWS ने चार AWS क्षेत्रों में पूर्वावलोकन के रूप में Amazon Bedrock Managed Agents for OpenAI (BMA) लॉन्च किया। [1][2]

## स्रोत

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. प्रकाशित 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (जांचा गया 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (जांचा गया 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (जांचा गया 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (जांचा गया 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (जांचा गया 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. प्रकाशित 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (जांचा गया 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (जांचा गया 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). प्रकाशित 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (जांचा गया 2026-12-29; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." संस्करण b6045a1e, 2026-12-29. https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai)

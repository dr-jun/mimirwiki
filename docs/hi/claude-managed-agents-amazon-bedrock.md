---
title: "अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स (Claude Managed Agents for Amazon Bedrock)"
subtitle: "क्लाउड एजेंट लूप, सत्र और ग्राहक-खाता टूल निष्पादन को प्रबंधित करने वाली अमेजन बेडराॅक प्रीव्यू सेवा"
canonical_url: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
language: hi
page_class: entity
revision_sha256: beedc4d8ad1a39448e5081d7b9415d4ede9ddf980c97e863042df0333b0a7ef2
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock)

# अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स (Claude Managed Agents for Amazon Bedrock)

> 1 दिसंबर, 2026 को प्रीव्यू में घोषित और 11 दिसंबर को AWS द्वारा विस्तृत, अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स उत्तर अमेरिका, दक्षिण अमेरिका, यूरोप और एशिया प्रशांत के 14 AWS क्षेत्रों (Regions) में क्लाउड-ट्यूंड एजेंट हार्नेस और सत्र जीवनचक्र को संचालित करता है। जबकि अमेजन बेडराॅक टर्न, रीट्राय, मेमोरी स्टोर और इवेंट स्ट्रीम का समन्वय करता है, वैसे ही बैश और फ़ाइल टूल जैसे अंतर्निहित टूल IAM भूमिकाओं (roles), अमेजन S3 और AgentCore गेटवे का उपयोग करके ग्राहक के AWS खाते में (AgentCore रनटाइम या स्व-होस्टेड के माध्यम से) टूल रनर के अंदर निष्पादित होते हैं।

अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स (Claude Managed Agents for Amazon Bedrock) अमेजन वेब सर्विसेज (AWS) और एंथ्रोपिक (Anthropic) की एक सार्वजनिक प्रीव्यू सेवा है जो ग्राहक-नियंत्रित टूल रनर में अंतर्निहित टूल चलाते समय अमेजन बेडराॅक के भीतर क्लाउड-आधारित ऑटोनॉमस एजेंटों के लिए एजेंट लूप, सत्र, इवेंट, और मॉडल कॉल को प्रबंधित करती है।

**अन्य नाम:** बेडराॅक पर क्लाउड मैनेज्ड एजेंट्स (Claude Managed Agents on Bedrock), बेडराॅक क्लाउड मैनेज्ड एजेंट्स (Bedrock Claude Managed Agents)

## मुख्य तथ्य

- **प्रदाता (Providers):** अमेजन वेब सर्विसेज (AWS) और एंथ्रोपिक (Anthropic) [1]
- **प्रीव्यू लॉन्च:** 1 दिसंबर, 2026 (सार्वजनिक प्रीव्यू) [1]
- **समर्थित क्षेत्र (Supported Regions):** 4 महाद्वीपों में 14 AWS क्षेत्र (स्थिति 2026-12-12) [5]
- **टूल निष्पादन:** AgentCore रनटाइम या स्व-होस्टेड रनर [7]
- **रिलीज़ चरण:** सार्वजनिक प्रीव्यू (GA तिथि की घोषणा नहीं की गई है) (स्थिति 2026-12-12) [5]

## बुनियादी जानकारी

- **सेवा का नाम:** क्लाउड मैनेज्ड एजेंट्स फॉर अमेजन बेडराॅक [1]
- **प्लेटफ़ॉर्म:** अमेजन बेडराॅक (AWS) [1]
- **मॉडल पार्टनर:** एंथ्रोपिक (Claude) [3]
- **प्रीव्यू की घोषणा:** 1 दिसंबर, 2026 [1]
- **क्षेत्रीय कवरेज:** 14 AWS क्षेत्र (प्रीव्यू) [5]
- **सत्र स्थितियाँ (Session States):** idle, running, terminated [6]

## आर्किटेक्चर और निष्पादन मॉडल

AWS ने 1 दिसंबर, 2026 को सार्वजनिक प्रीव्यू में अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स की घोषणा की, जिसके बाद 2 दिसंबर को एंथ्रोपिक का उत्पाद अवलोकन और 11 दिसंबर को एक AWS तकनीकी आर्किटेक्चर ब्लॉग पोस्ट आया[1][2][3]। यह सेवा AWS बुनियादी ढांचे के भीतर टूल कॉल, संदर्भ हैंडलिंग, रीट्राय, कोऑर्डिनेटर-सबएजेंट कॉल और लगातार मेमोरी स्टोर का प्रबंधन करते हुए, क्लाउड मॉडल के लिए विशेष रूप से ट्यून किए गए कंपोज़ेबल API और एक एजेंट हार्नेस प्रदान करती है[3][4][5]।

बेडराॅक परिनियोजन मॉडल में, अमेजन बेडराॅक एजेंट लूप और मॉडल इनवोकेशन को चलाता है, जबकि बैश और फ़ाइल टूल जैसे अंतर्निहित टूल ग्राहक के अपने AWS खाते में टूल रनर के अंदर निष्पादित होते हैं[7]। ग्राहक टूल रनर को अमेजन बेडराॅक AgentCore रनटाइम पर प्रति-सत्र कंटेनर के रूप में (cma-tool-runner नामक अमेजन ECR रिपॉजिटरी द्वारा समर्थित) परिनियोजित कर सकते हैं या अपनी मशीनों पर स्व-होस्टेड टूल रनर को कनेक्ट कर सकते हैं[5][7]। आवश्यक IAM संसाधनों में ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (या CmaSelfHostedToolRunnerRole), और एक ClaudeManagedAgentsCaller पॉलिसी शामिल हैं[7]।

## सत्र, इवेंट और क्षेत्रीय उपलब्धता

प्रत्येक सत्र एक एजेंट के साथ एक बातचीत का प्रतिनिधित्व करता है जो आर्काइव या डिलीट होने तक टर्न के बीच स्थिति को बनाए रखता है[6]। एक सत्र तीन अवस्थाओं के बीच बदलता है: idle (उपयोगकर्ता इनपुट, टूल-कॉल अनुमोदन, या कस्टम टूल परिणामों की प्रतीक्षा कर रहा है), running (सक्रिय रूप से एक टर्न या अंतर्निहित टूल निष्पादित कर रहा है), और terminated (आर्काइव या विफलता द्वारा समाप्त, आगे किसी भी इवेंट को स्वीकार नहीं करता है)[6]। जब कोई टर्न समाप्त होता है, तो एक session.status_idle इवेंट stop_reason.type को end_turn, requires_action, या retries_exhausted के रूप में रिपोर्ट करता है, जिसमें मॉडल अस्वीकृतियां stop_details में सामने आती हैं[6]।

प्रीव्यू के दौरान, अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स 14 AWS क्षेत्रों में उपलब्ध है: US East (N. Virginia), US East (Ohio), US West (Oregon), Canada (Central), South America (Sao Paulo), Europe (Frankfurt), Europe (Ireland), Europe (London), Europe (Stockholm), Asia Pacific (Mumbai), Asia Pacific (Seoul), Asia Pacific (Singapore), Asia Pacific (Sydney), और Asia Pacific (Tokyo)[5]।

## प्रीव्यू सीमाएं और पुष्ट न की गई वस्तुएं

AWS दस्तावेज़ एंथ्रोपिक के स्टैंडअलोन API की तुलना में कई प्रीव्यू सीमाओं को परिभाषित करता है[5]। मॉडल को अमेजन बेडराॅक इन्फफेरेंस प्रोफ़ाइल ID द्वारा निर्दिष्ट किया जाना चाहिए (उदाहरण के लिए, us.anthropic.claude-sonnet-5-5), सादे क्लाउड मॉडल नामों को अस्वीकार कर दिया जाता है, और inference_geo को सीधे सेट नहीं किया जा सकता है[5]। अंतर्निहित web_fetch और web_search टूल अनुपलब्ध हैं (वेब सर्च इसके बजाय AgentCore गेटवे के माध्यम से रूट होती है), MCP सर्वर को AgentCore गेटवे के माध्यम से जोड़ा जाना चाहिए, और कोई environments API, एंथ्रोपिक स्किल्स API, files API, या vaults API नहीं है; ग्राहक रनटाइम पर अमेजन S3 फ़ोल्डर/फ़ाइलों को माउंट करते हैं और AWS सीक्रेट्स मैनेजर से अल्पकालिक क्रेडेंशियल्स प्राप्त करते हैं[5]।

किसी प्रोजेक्ट के भीतर, प्रोजेक्ट पर IAM अनुमति से परे कोई अंतर्निहित प्रति-उपयोगकर्ता आइसोलेशन नहीं है, और JWT/on-behalf-of अंत-उपयोगकर्ता पहचान निजी प्रीव्यू तक सीमित है[5]। 12 दिसंबर, 2026 तक, सामान्य उपलब्धता (GA) तिथि, प्रीव्यू-पश्चात मूल्य निर्धारण या SLA परिवर्तन, और स्वतंत्र उत्पादन-स्केल बेंचमार्क अपुष्ट बने हुए हैं[1][5]।

## खाता पूर्वापेक्षाएँ और IAM भूमिकाएँ (IAM Roles)

AWS ग्राहक खाते में IAM और रनटाइम पूर्वापेक्षाओं को प्रोविज़न करने के लिए कंसोल वर्कफ़्लो और एक AWS क्लाउडफ़ॉर्मेशन टेम्पलेट प्रदान करता है[7]। प्रबंधित टूल निष्पादन ClaudeManagedAgentsSessionRole (एजेंट की execution_identity के रूप में सेवा द्वारा ग्रहण किया जाता है), AgentCore कंटेनर के लिए CmaToolRunnerRuntimeRole, cma-tool-runner नामक एक अमेजन ECR रिपॉजिटरी, cma_tool_runner नामक एक AgentCore रनटाइम, और ClaudeManagedAgentsCaller पॉलिसी का उपयोग करता है[7]।

जो ग्राहक सख्ती से अपनी मशीनों पर टूल चलाते हैं, वे ECR रिपॉजिटरी और AgentCore रनटाइम को छोड़ सकते हैं और इसके बजाय सत्र भूमिका और कॉलर पॉलिसी के साथ CmaSelfHostedToolRunnerRole को प्रोविज़न कर सकते हैं, जबकि कॉलर पॉलिसी स्पष्ट रूप से bedrock:CreateAnthropicSessionConnection को अस्वीकार करती है ताकि एप्लिकेशन कॉलर सीधे टूल रनर को संलग्न न कर सकें[7]।

## अक्सर पूछे जाने वाले प्रश्न

### अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स क्या प्रबंधित करता है?

अमेजन बेडराॅक क्लाउड-ट्यूंड एजेंट लूप, सत्र, इवेंट, रीट्राय, मेमोरी स्टोर और मॉडल कॉल को प्रबंधित करता है, जबकि बैश और फ़ाइल टूल जैसे अंतर्निहित टूल ग्राहक के AWS खाते या स्व-होस्टेड मशीन के अंदर एक टूल रनर में चलते हैं। [3][4][7]

### कौन से AWS क्षेत्र प्रीव्यू का समर्थन करते हैं?

प्रीव्यू 14 AWS क्षेत्रों में उपलब्ध है: N. Virginia, Ohio, Oregon, Canada (Central), Sao Paulo, Frankfurt, Ireland, London, Stockholm, Mumbai, Seoul, Singapore, Sydney, और Tokyo। [5]

### स्टैंडअलोन एंथ्रोपिक API की तुलना में मुख्य प्रीव्यू सीमाएं क्या हैं?

मॉडल को बेडराॅक इन्फफेरेंस प्रोफ़ाइल ID का उपयोग करना चाहिए, अंतर्निहित web_fetch और web_search अनुपलब्ध हैं (इसके बजाय AgentCore गेटवे का उपयोग करें), MCP सर्वर के लिए AgentCore गेटवे की आवश्यकता होती है, और फ़ाइलें/क्रेडेंशियल्स एंथ्रोपिक फ़ाइलों या वॉल्ट API के बजाय अमेजन S3 और AWS सीक्रेट्स मैनेजर का उपयोग करते हैं। [5]

### एक सत्र अपनी निष्पादन स्थिति की रिपोर्ट कैसे करता है?

सत्र idle, running, और terminated अवस्थाओं से गुजरते हैं; जब कोई टर्न रुकता है, तो session.status_idle इवेंट stop_reason.type को end_turn, requires_action, या retries_exhausted के रूप में रिपोर्ट करता है। [6]

## उद्धृत करने योग्य वाक्य

- AWS ने 1 दिसंबर, 2026 को सार्वजनिक प्रीव्यू में अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स की घोषणा की, और 11 दिसंबर, 2026 को अपना तकनीकी आर्किटेक्चर वॉकथ्रू प्रकाशित किया। [1][2][3]
- यह प्रीव्यू उत्तर अमेरिका, दक्षिण अमेरिका, यूरोप और एशिया प्रशांत में 14 AWS क्षेत्रों में उपलब्ध है, जिसमें एशिया प्रशांत (Seoul) शामिल है। [5]
- अमेजन बेडराॅक एजेंट लूप और मॉडल कॉल चलाता है जबकि अंतर्निहित टूल IAM भूमिकाओं के तहत AgentCore रनटाइम या स्व-होस्टेड मशीनों पर ग्राहक-खाता टूल रनर में चलते हैं। [4][5][7]
- प्रीव्यू सीमाओं के लिए बेडराॅक इन्फफेरेंस प्रोफ़ाइल ID की आवश्यकता होती है, AgentCore गेटवे के माध्यम से MCP और वेब सर्च को रूट किया जाता है, एंथ्रोपिक फ़ाइलों और वॉल्ट API को अमेजन S3 और AWS सीक्रेट्स मैनेजर से बदला जाता है, और JWT पहचान को निजी प्रीव्यू तक प्रतिबंधित किया जाता है। [5]

## समयरेखा

- 2026-12-01: AWS ने अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स के सार्वजनिक प्रीव्यू की घोषणा की। [1]
- 2026-12-02: एंथ्रोपिक ने AWS पर क्लाउड प्लेटफ़ॉर्म के साथ-साथ अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स का अपना उत्पाद अवलोकन प्रकाशित किया। [3]
- 2026-12-11: AWS ने प्रीव्यू आर्किटेक्चर, सत्रों और ग्राहक-खाता टूल रनर का विवरण देने वाला एक मशीन लर्निंग ब्लॉग डीप डाइव प्रकाशित किया। [2]

## स्रोत

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). प्रकाशित 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (जांचा गया 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). प्रकाशित 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (जांचा गया 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). प्रकाशित 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (जांचा गया 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (जांचा गया 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (जांचा गया 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (जांचा गया 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (जांचा गया 2026-12-12; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "अमेजन बेडराॅक के लिए क्लाउड मैनेज्ड एजेंट्स (Claude Managed Agents for Amazon Bedrock)." संस्करण beedc4d8, 2026-12-12. https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock)

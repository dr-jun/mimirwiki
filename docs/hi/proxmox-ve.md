---
title: "प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox Virtual Environment / Proxmox VE)"
subtitle: "KVM, LXC, क्लस्टरिंग और सॉफ्टवेयर-परिभाषित स्टोरेज को जोड़ने वाला ओपन-सोर्स एंटरप्राइज सर्वर वर्चुअलाइजेशन प्लेटफॉर्म"
canonical_url: https://mimirwiki.com/hi/wiki/proxmox-ve
language: hi
page_class: entity
revision_sha256: 06f2e52b687975e75dcd82628e26cbdd214d1c9e1888367eacd45eae31a6382e
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/hi/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/hi/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/hi/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/hi/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/hi/wiki/proxmox-ve](https://mimirwiki.com/hi/wiki/proxmox-ve)

# प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox Virtual Environment / Proxmox VE)

> Proxmox VE एक AGPLv3-लाइसेंस प्राप्त ओपन-सोर्स वर्चुअलाइजेशन प्लेटफॉर्म है जो KVM वर्चुअल मशीन, LXC कंटेनर, मल्टी-मास्टर क्लस्टरिंग और एकीकृत डिजास्टर रिकवरी को जोड़ता है। इसका नवीनतम संस्करण Proxmox VE 9.3 (25 नवंबर, 2026) Debian Trixie (13.8), Kernel 7.0 (7.3 वैकल्पिक), QEMU 11.1, LXC 7.0, ZFS 2.4 और Ceph Tentacle/Umbrella पर चलता है, जबकि वैकल्पिक वार्षिक एंटरप्राइज सब्सक्रिप्शन €120, €370, €550 या €1,100 प्रति CPU सॉकेट हैं। 22 दिसंबर, 2026 को प्रॉक्समॉक्स ने spiceterm (<3.4.3) और vncterm (<1.9.3) में CVE-2026-157312 (CVSS 3.1: 9.9, CVSS 4.0: 9.4) सहित पांच कंसोल कमजोरियों के सुधार हेतु एडवाइजरी PSA-2026-00144-1 जारी की; xterm.js-आधारित कंसोल अप्रभावित रहे और 25 दिसंबर, 2026 तक किसी वास्तविक शोषण की पुष्टि नहीं हुई थी।

प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox Virtual Environment / Proxmox VE) प्रॉक्समॉक्स सर्वर सॉल्यूशंस जीएमबीएच (Proxmox Server Solutions GmbH) द्वारा विकसित एक ओपन-सोर्स सर्वर वर्चुअलाइजेशन प्रबंधन प्लेटफॉर्म है। GNU अफैरो जनरल पब्लिक लाइसेंस संस्करण 3 (AGPLv3) के तहत लाइसेंस प्राप्त यह प्लेटफॉर्म एक ही वेब-आधारित और CLI प्रबंधन स्टैक में KVM हाइपरवाइजर, लिनक्स कंटेनर्स (LXC), सॉफ्टवेयर-परिभाषित स्टोरेज, नेटवर्किंग और उच्च-उपलब्धता (HA) क्लस्टरिंग को एकीकृत करता है।

**अन्य नाम:** Proxmox VE, PVE, प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox Virtual Environment)

## मुख्य तथ्य

- **विकासकर्ता:** Proxmox Server Solutions GmbH [2]
- **लाइसेंस:** GNU अफैरो जनरल पब्लिक लाइसेंस v3 (AGPLv3) [2]
- **नवीनतम संस्करण:** Proxmox VE 9.3 (25 नवंबर, 2026) (स्थिति 2026-11-25) [3]
- **सब्सक्रिप्शन मूल्य निर्धारण:** €120 / €370 / €550 / €1,100 प्रति CPU सॉकेट/वर्ष [4]
- **सुरक्षा एडवाइजरी PSA-2026-00144-1:** spiceterm >= 3.4.3, vncterm >= 1.9.3 में ठीक किया गया (स्थिति 2026-12-22) [5]

## बुनियादी जानकारी

- **उत्पाद:** प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox Virtual Environment / Proxmox VE) [1]
- **विकासकर्ता:** Proxmox Server Solutions GmbH [2]
- **लाइसेंस:** GNU AGPLv3 [2]
- **मुख्य वर्चुअलाइजेशन:** KVM (पूर्ण VMs) और LXC (कंटेनर) [1]
- **नवीनतम संस्करण:** 9.3 (25 नवंबर, 2026 को जारी) (स्थिति 2026-11-25) [3]
- **आधार OS (9.3):** Debian Trixie (13.8), Kernel 7.0 (7.3 वैकल्पिक) [3]
- **प्रमुख घटक (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **वार्षिक सब्सक्रिप्शन स्तर:** €120 / €370 / €550 / €1,100 प्रति सॉकेट [4]

## अवलोकन और आर्किटेक्चर

**प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox Virtual Environment / Proxmox VE)** एक ओपन-सोर्स, डेबियन-आधारित सर्वर वर्चुअलाइजेशन प्रबंधन प्लेटफॉर्म है, जिसे **Proxmox Server Solutions GmbH** द्वारा विकसित और अनुरक्षित किया जाता है।[1][2] **GNU अफैरो जनरल पब्लिक लाइसेंस, संस्करण 3 (AGPLv3)** के तहत जारी यह प्लेटफॉर्म एक ही सॉफ्टवेयर-परिभाषित प्लेटफॉर्म पर हल्के **लिनक्स कंटेनर्स (Linux Containers / LXC)** के साथ **KVM पूर्ण वर्चुअलाइजेशन** (लिनक्स और विंडोज वर्चुअल मशीनों के लिए) को जोड़ता है।[1][2]

प्रशासक एक एकीकृत वेब इंटरफेस या कमांड-लाइन टूल्स के माध्यम से कंप्यूट नोड्स, सॉफ्टवेयर-परिभाषित स्टोरेज, सॉफ्टवेयर-परिभाषित नेटवर्किंग, बैकअप और उच्च-उपलब्धता (HA) मल्टी-मास्टर क्लस्टर का प्रबंधन करते हैं।[1][2][4] Proxmox VE को ISO इमेज से सीधे बेयर मेटल (bare metal) पर या मौजूदा डेबियन इंस्टॉलेशन के ऊपर इंस्टॉल किया जा सकता है।[2]

## Proxmox VE 9.3 रिलीज और मुख्य विशेषताएं

**Proxmox VE 9.3** को **25 नवंबर, 2026** को जारी किया गया था, जो **Debian Trixie (13.8)** पर निर्मित है और इसमें स्थिर डिफॉल्ट के रूप में **7.0 लिनक्स कर्नेल** (तथा एक विकल्प के रूप में कर्नेल **7.3**) उपलब्ध है।[3] बंडल किए गए स्टैक घटकों में **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5** और **Ceph Umbrella 21.2.0** शामिल हैं।[3]

Proxmox VE 9.3 रोडमैप नोट्स में रेखांकित प्रमुख नई विशेषताओं में शामिल हैं:[3]

- **निर्देशित साझा LVM और मल्टीपाथ सेटअप:** `Datacenter -> SAN` के अंतर्गत एक नया SAN दृश्य क्लस्टर नोड्स में LUNs के लिए पथ और उपयोग की स्थिति प्रदर्शित करता है तथा iSCSI, फाइबर चैनल (Fibre Channel) और NVMe over Fabrics पर साझा LVMs के लिए निर्देशित सेटअप प्रदान करता है।[3]
- **संरचित परिचालन लॉग:** सिस्टम लॉग पैनल में रंग-कोडित जर्नल दृश्य, `Node -> System` के अंतर्गत एक नया API एक्सेस लॉग पैनल और `Node -> Updates` के अंतर्गत पैकेज लेनदेन व चेंजलॉग प्रदर्शित करने वाला एक APT हिस्ट्री पैनल।[3]
- **सॉफ्टवेयर-परिभाषित नेटवर्किंग अपडेट:** WireGuard फैब्रिक संवर्द्धन सहित SDN जोन और फैब्रिक में सुधार।[3]

## सब्सक्रिप्शन और सहायता स्तर

जबकि Proxmox VE सोर्स कोड AGPLv3 के तहत निःशुल्क है, प्रॉक्समॉक्स वार्षिक प्रति-CPU-सॉकेट सब्सक्रिप्शन प्रदान करता है जो एंटरप्राइज रिपॉजिटरी (Enterprise Repository) तक पहुंच, प्रॉक्समॉक्स डेटासेंटर मैनेजर (Proxmox Datacenter Manager) एकीकरण और स्तरीय तकनीकी सहायता प्रदान करते हैं (शुद्ध मूल्य, VAT को छोड़कर):[2][4]

| सब्सक्रिप्शन स्तर | वार्षिक मूल्य (प्रति CPU सॉकेट) | प्रमुख सहायता शर्तें |
| --- | --- | --- |
| **Community (कम्युनिटी)** | **€120** | सामुदायिक फोरम सहायता; Enterprise Repository [4] |
| **Basic (बेसिक)** | **€370** | 3 सहायता टिकट/वर्ष; 1 कार्य-दिवस में प्रतिक्रिया [4] |
| **Standard (स्टैंडर्ड)** | **€550** | 10 सहायता टिकट/वर्ष; 4 घंटे में प्रतिक्रिया; 2026 के अंत तक 24/7 सहायता निर्धारित; SSH रिमोट सहायता और ऑफलाइन अपडेट [4] |
| **Premium (प्रीमियम)** | **€1,100** | असीमित टिकट; 2 घंटे में प्रतिक्रिया; 24/7 सहायता (19 अक्टूबर, 2026 से उपलब्ध); SSH रिमोट सहायता और ऑफलाइन अपडेट [4] |

## कंसोल सुरक्षा एडवाइजरी: PSA-2026-00144-1 और CVE-2026-157312

**22 दिसंबर, 2026** को प्रॉक्समॉक्स ने आधिकारिक सुरक्षा एडवाइजरी **`PSA-2026-00144-1`** प्रकाशित की, जिसमें SPICE और VNC पर वर्चुअल कंसोल प्रदान करने वाले होस्ट-साइड प्रोग्राम **`spiceterm`** और **`vncterm`** में कई कमजोरियों को संबोधित किया गया।[5] प्रॉक्समॉक्स ने बताया कि इन खामियों के कारण **उन कंसोल तक पहुंच रखने वाला एक प्रमाणित हमलावर होस्ट पर रूट (root) के रूप में मनमाना कोड निष्पादित कर सकता था**।[5] महत्वपूर्ण रूप से, **`xterm.js`-आधारित कंसोल प्रभावित नहीं हुए थे**।[5] इन समस्याओं की खोज और निजी तौर पर रिपोर्ट **John JEAN (Wargan)** द्वारा की गई थी, और प्रॉक्समॉक्स ने एडवाइजरी के तहत पांच पहचानकर्ताओं को एक साथ रखा: **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`**, और **`CVE-2026-157866`**।[5]

| मद | विवरण |
| --- | --- |
| **प्राथमिक एडवाइजरी** | `PSA-2026-00144-1` (22 दिसंबर, 2026 को प्रकाशित) [5] |
| **सबसे गंभीर ट्रैक की गई ID** | **`CVE-2026-157312`** (3.4.3 से पहले के `spiceterm` में हीप/इंटीजर ओवरफ्लो; CNA: VulnCheck) [7][8] |
| **गंभीरता रेटिंग** | **CVSS v3.1: 9.9 (अति गंभीर / Critical)**; **CVSS v4.0: 9.4 (अति गंभीर / Critical)** (VulnCheck द्वारा निर्धारित; NVD पृष्ठ स्थिति: `Awaiting Enrichment`) [7] |
| **प्रभावित / सुरक्षित कंसोल** | प्रभावित: Proxmox VE <= 9.3, SPICE (`spiceterm <= 3.4.2`) और VNC (`vncterm <= 1.9.2`) कंसोल। **अप्रभावित:** `xterm.js`-आधारित कंसोल [5][9] |
| **सुधारे गए पैकेज संस्करण** | **`spiceterm >= 3.4.3`** और **`vncterm >= 1.9.3`** [5][6] |
| **शोषण की स्थिति** | **25 दिसंबर, 2026** तक **कोई पुष्ट रिपोर्ट नहीं**; CISA के ज्ञात शोषित कमजोरियों (Known Exploited Vulnerabilities / KEV) कैटलॉग में सूचीबद्ध नहीं [10] |

आधिकारिक `spiceterm` गिट रिपॉजिटरी के अनुसार, संस्करण `3.4.3` को 22 दिसंबर, 2026 को जारी किया गया, जिसमें अनुरोधित टर्मिनल आकारों को सीमित करने, `vdagent` चंक और संदेश आकारों को मान्य करने, कर्सर बैकिंग मेमोरी को ठीक करने और प्रमाणीकरण अनुरोधों को सीमित करने संबंधी सुधार शामिल थे।[6] खोजकर्ता की एडवाइजरी (**John Jean, Wargan**) निर्दिष्ट करती है कि प्रभावित इंस्टॉलेशन **Proxmox VE 9.3 और उससे पहले के संस्करण** (`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`) हैं और इसके लिए किसी कंटेनर पर **`VM.Console`** अनुमति रखने वाले खाते की आवश्यकता होती है (या, एम्बेडेड `LibVNCServer` समस्या के लिए, सीरियल डिस्प्ले वाली VM पर कंसोल एक्सेस या `PVEVMAdmin` की आवश्यकता होती है)।[9] **StepSecurity** के वेंडर विश्लेषण में उल्लेख किया गया कि **Proxmox VE 8** का समर्थन अगस्त 2026 में समाप्त हो गया था, **24 दिसंबर, 2026** तक `pve-no-subscription` रिपॉजिटरी में इसके लिए कोई पैच किया गया पैकेज नहीं मिला, और **25 दिसंबर, 2026** तक वास्तविक दुनिया (in-the-wild) में किसी ज्ञात शोषण की सूचना नहीं मिली।[10]

प्रभावित परिनियोजनों के लिए, प्रशासक `dpkg-query -W spiceterm vncterm` के साथ प्रत्येक नोड पर इंस्टॉल किए गए संस्करणों की जांच कर सकते हैं, `apt update && apt install --only-upgrade spiceterm vncterm` के माध्यम से पैकेजों को अपडेट कर सकते हैं (StepSecurity नोट करता है कि इन दो पैकेजों को अपग्रेड करने के लिए होस्ट को रीबूट करने या गेस्ट को रोकने की आवश्यकता नहीं है), और जहां तत्काल पैचिंग संभव नहीं है वहां `VM.Console` अनुमतियों को प्रतिबंधित कर सकते हैं।[5][10] अलग से, एक दिन बाद **23 दिसंबर, 2026** को, प्रॉक्समॉक्स ने एक भिन्न QEMU `vhost-net` गेस्ट-टू-होस्ट एस्केप के लिए **`PSA-2026-00148-1`** (`CVE-2026-137688`) जारी किया, जिसे `pve-qemu-kvm >= 11.1.3-5` में ठीक किया गया है।[5]

## अक्सर पूछे जाने वाले प्रश्न

### प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox VE) क्या है?

Proxmox VE एक ओपन-सोर्स, डेबियन-आधारित सर्वर वर्चुअलाइजेशन प्रबंधन प्लेटफॉर्म है, जिसे GNU AGPLv3 लाइसेंस के तहत Proxmox Server Solutions GmbH द्वारा विकसित किया गया है। यह एक ही वेब UI और CLI में KVM वर्चुअल मशीन, LXC कंटेनर, स्टोरेज, नेटवर्किंग और उच्च-उपलब्धता क्लस्टरिंग को एकीकृत करता है। [1][2]

### Proxmox VE का नवीनतम संस्करण कौन सा है और यह कब जारी किया गया था?

Proxmox VE 9.3 को 25 नवंबर, 2026 को जारी किया गया था, जो स्थिर डिफॉल्ट के रूप में Kernel 7.0 (Kernel 7.3 वैकल्पिक), QEMU 11.1, LXC 7.0, ZFS 2.4 और Ceph Tentacle 20.2.5 / Umbrella 21.2.0 के साथ Debian Trixie (13.8) पर आधारित है। [3]

### Proxmox VE सब्सक्रिप्शन की कीमत कितनी है?

वार्षिक प्रति-CPU-सॉकेट शुद्ध कीमतें €120 (Community), €370 (Basic), €550 (Standard) और €1,100 (Premium) हैं। Premium 24/7 सहायता 19 अक्टूबर, 2026 को उपलब्ध हो गई थी, और Standard 24/7 सहायता 2026 के अंत तक निर्धारित है। [4]

### PSA-2026-00144-1 और CVE-2026-157312 से कौन से Proxmox VE कंसोल प्रभावित हैं?

spiceterm (3.4.3 से पहले) और vncterm (1.9.3 से पहले) द्वारा संचालित SPICE और VNC वर्चुअल कंसोल प्रभावित हैं, जिससे एक प्रमाणित कंसोल उपयोगकर्ता होस्ट रूट के रूप में मनमाना कोड चला सकता है। प्रॉक्समॉक्स स्पष्ट रूप से बताता है कि xterm.js-आधारित कंसोल प्रभावित नहीं हैं। [5]

### प्रशासक Proxmox VE नोड्स पर CVE-2026-157312 की जांच और सुधार कैसे करते हैं?

यह पुष्टि करने के लिए कि spiceterm >= 3.4.3 और vncterm >= 1.9.3 इंस्टॉल हैं या नहीं, dpkg-query -W spiceterm vncterm चलाएं, और apt update && apt install --only-upgrade spiceterm vncterm के साथ सुधार लागू करें। जहां पैचिंग में देरी हो रही है, वहां VM.Console एक्सेस को प्रतिबंधित करें। वास्तविक दुनिया में सक्रिय शोषण की पुष्टि नहीं हुई है। [5][10]

### क्या Proxmox VE 8 के लिए CVE-2026-157312 को ठीक किया गया था?

StepSecurity के अनुसार, 24 दिसंबर, 2026 तक pve-no-subscription रिपॉजिटरी में Proxmox VE 8 के लिए कोई पैच किया गया पैकेज नहीं मिला; StepSecurity ने उल्लेख किया कि Proxmox VE 8 का समर्थन अगस्त 2026 में समाप्त हो गया था। [10]

## उद्धृत करने योग्य वाक्य

- Proxmox VE एक AGPLv3-लाइसेंस प्राप्त ओपन-सोर्स सर्वर वर्चुअलाइजेशन प्लेटफॉर्म है जो KVM और LXC को जोड़ता है तथा Proxmox Server Solutions GmbH द्वारा विकसित किया गया है। [1][2]
- Proxmox VE 9.3 को 25 नवंबर, 2026 को Debian Trixie (13.8) पर Kernel 7.0 डिफॉल्ट (7.3 वैकल्पिक), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5 और Ceph Umbrella 21.2.0 के साथ लॉन्च किया गया। [3]
- प्रति CPU सॉकेट वार्षिक सब्सक्रिप्शन शुद्ध मूल्य €120 (Community), €370 (Basic), €550 (Standard) और €1,100 (Premium, 19 अक्टूबर, 2026 से 24/7 सहायता के साथ) है। [4]
- आधिकारिक एडवाइजरी PSA-2026-00144-1 (22 दिसंबर, 2026) John JEAN (Wargan) द्वारा रिपोर्ट किए गए पांच CVEs (CVE-2026-157310 से 157313 तक और CVE-2026-157866) को कवर करती है और उन्हें spiceterm >= 3.4.3 तथा vncterm >= 1.9.3 में ठीक करती है। [5]
- प्रॉक्समॉक्स का कहना है कि xterm.js-आधारित कंसोल PSA-2026-00144-1 से प्रभावित नहीं हुए थे। [5]
- NVD और MITRE रिकॉर्ड CVE-2026-157312 (VulnCheck द्वारा निर्धारित) को CVSS v3.1 9.9 (Critical) और CVSS v4.0 9.4 (Critical) पर सूचीबद्ध करते हैं, जिसमें NVD स्थिति Awaiting Enrichment दिखा रहा है। [7][8]
- खोजकर्ता John Jean (Wargan) ने प्रभावित संस्करणों को Proxmox VE 9.3 और उससे पहले के संस्करणों (spiceterm <= 3.4.2, vncterm <= 1.9.2) के रूप में निर्दिष्ट किया है, जिसके लिए कंटेनर पर VM.Console एक्सेस (या एम्बेडेड LibVNCServer समस्या के लिए सीरियल-डिस्प्ले VM / PVEVMAdmin) की आवश्यकता होती है। [9]
- StepSecurity को 24 दिसंबर, 2026 तक pve-no-subscription में समर्थन-समाप्त (end-of-support) Proxmox VE 8 के लिए कोई पैच किया गया पैकेज नहीं मिला, और 25 दिसंबर, 2026 तक किसी पुष्ट वास्तविक शोषण (तथा किसी CISA KEV प्रविष्टि) की सूचना नहीं मिली। [10]
- अलग से, PSA-2026-00148-1 (23 दिसंबर, 2026) ने pve-qemu-kvm >= 11.1.3-5 में CVE-2026-137688 को संबोधित किया। [5]

## समयरेखा

- 2026-10-19: प्रॉक्समॉक्स Premium 24/7 सहायता मौजूदा Premium ग्राहकों सहित सभी के लिए उपलब्ध हुई। [4]
- 2026-11-25: Debian Trixie (13.8) पर Kernel 7.0, QEMU 11.1, LXC 7.0, ZFS 2.4 और निर्देशित साझा LVM/मल्टीपाथ सेटअप के साथ Proxmox VE 9.3 जारी हुआ। [3]
- 2026-12-17: शोधकर्ता John JEAN (Wargan) ने निजी तौर पर प्रॉक्समॉक्स को CVE-2026-157312 की रिपोर्ट दी। [9][10]
- 2026-12-22: प्रॉक्समॉक्स ने PSA-2026-00144-1 प्रकाशित किया और spiceterm 3.4.3 तथा vncterm 1.9.3 जारी किए; VulnCheck ने CVE-2026-157312 (CVSS 3.1 9.9 / v4.0 9.4) प्रकाशित किया। [5][6][7][8]
- 2026-12-23: प्रॉक्समॉक्स ने अलग एडवाइजरी PSA-2026-00148-1 (CVE-2026-137688) प्रकाशित की, जिसे pve-qemu-kvm >= 11.1.3-5 में ठीक किया गया। [5]
- 2026-12-24: StepSecurity ने CVE-2026-157312 का विश्लेषण प्रकाशित किया, जिसमें उल्लेख किया गया कि 24 दिसंबर, 2026 तक pve-no-subscription में EOL Proxmox VE 8 के लिए कोई पैच किया गया पैकेज नहीं मिला। [10]
- 2026-12-25: StepSecurity ने CVE-2026-157312 के किसी पुष्ट वास्तविक शोषण न होने की सूचना दी और उल्लेख किया कि यह CISA के Known Exploited Vulnerabilities कैटलॉग में नहीं है। [10]

## स्रोत

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (जांचा गया 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (जांचा गया 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (जांचा गया 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (जांचा गया 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). प्रकाशित 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (जांचा गया 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (जांचा गया 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). प्रकाशित 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (जांचा गया 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). प्रकाशित 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (जांचा गया 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). प्रकाशित 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (जांचा गया 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. प्रकाशित 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (जांचा गया 2026-12-27; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "प्रॉक्समॉक्स वर्चुअल एनवायरनमेंट (Proxmox Virtual Environment / Proxmox VE)." संस्करण 06f2e52b, 2026-12-27. https://mimirwiki.com/hi/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/hi/wiki/proxmox-ve](https://mimirwiki.com/hi/wiki/proxmox-ve)

> Bu, [README](../../README.md) dosyasının Türkçe çevirisidir.

# 90 Günlük Siber Güvenlik Çalışma Planı
<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
[![Tüm Katkıda Bulunanlar](https://img.shields.io/badge/all_contributors-11-orange.svg?style=flat-square)](#contributors-)
<!-- ALL-CONTRIBUTORS-BADGE:END -->

<a href="https://trendshift.io/repositories/1948" target="_blank"><img src="https://trendshift.io/api/badge/repositories/1948" alt="farhanashrafdev%2F90DaysOfCyberSecurity | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/></a>

## 📚 İçindekiler

- [Giriş](#-giriş)
- [Hedefler ve Kitle](#-hedefler-ve-kitle)
- [Buradan Başlayın](#-buradan-başlayın)
- Günlük Plan
  - [Gün 1-7: Network+](#gün-1-7-network)
  - [Gün 8-14: Security+](#gün-8-14-security)
  - [Gün 15-28: Linux](#gün-15-28-linux)
  - [Gün 29-42: Python](#gün-29-42-python)
  - [Gün 43-56: Trafik Analizi](#gün-43-56-trafik-analizi)
  - [Gün 57-63: Git](#gün-57-63-git)
  - [Gün 64-70: ELK](#gün-64-70-elk)
  - [Gün 71-77: Bulut Platformları (GCP, AWS veya Azure)](#gün-71-77-bulut-platformları)
  - [Gün 78-84: Tekrar ve Pratik](#gün-78-84-tekrar-ve-pratik)
  - [Gün 85-90: Hacking](#gün-85-90-hacking)
- Bonus: İşe Girmek
  - [Gün 91-92: Tek Sayfalık Özgeçmiş](#gün-91-92-tek-sayfalık-özgeçmiş)
  - [Gün 93-95: Nereye ve Nasıl Başvurulur](#gün-93-95-nereye-ve-nasıl-başvurulur)
- [Çeviriler](#çeviriler)
- [Katkıda Bulunanlar](#-katkıda-bulunanlar)

## 📘 Giriş

**90 Günde Siber Güvenlik** meydan okumasına hoş geldiniz!  
Bu depo, siber güvenlikte sağlam bir temel oluşturmanıza yardımcı olmak için hazırlanmış, kendi hızınızda ilerleyebileceğiniz 90 günlük yapılandırılmış bir çalışma planı sunar. İster alana yeni adım atmak isteyen biri, ister becerilerini geliştirmeyi hedefleyen bir profesyonel olun, bu yol haritasında özenle seçilmiş çok sayıda kaynak, uygulamalı görev ve öğrenme materyali bulacaksınız.

Günlük modüller, aşağıdakiler dahil temel ve ileri düzey konuları kapsar:

- Ağ temelleri (Network+)
- Güvenlik ilkeleri (Security+)
- Linux temelleri ve kabuk betikleri (shell scripting)
- Güvenlik görevleri için Python programlama
- Trafik analizi ve paket inceleme
- Git ile sürüm kontrolü
- SIEM araçları ve ELK yığını ile log analizi
- GCP, AWS ve Azure ile bulut güvenliği
- Sızma testi ve etik hacking
- İşe girmek: tek sayfalık özgeçmiş ve career-ops ile yapay zekâ destekli iş arama süreci

Her gün, planın dışına çıkmamanıza yardımcı olacak uygulanabilir görevler, eğitimler ve okuma materyalleriyle tasarlanmıştır. Kaynakların tam listesi için [`learn.md`](./learn.md) dosyasına bakın.

## 🎯 Hedefler ve Kitle

### 📌 Hedefler

Bu 90 günlük planın temel amacı, öğrenenlerin şunları yapmasına yardımcı olmaktır:

- Temel siber güvenlik kavramları ve uygulamalarında sağlam bir altyapı oluşturmak.
- Günlük alıştırmalar ve gerçek dünyada kullanılan araçlarla uygulamalı deneyim kazanmak.
- CompTIA Network+ ve Security+ gibi sertifikalar için gereken teknik becerileri geliştirmek.
- Ağ güvenliği, sistem sıkılaştırma (hardening), bulut güvenliği, betik yazma ve etik hacking gibi temel alanları keşfetmek.
- Kalıcı öğrenmeyi ve uzun vadeli gelişimi desteklemek için 90 gün boyunca düzenli bir öğrenme alışkanlığı edinmek.

Bu yolculuğun sonunda çeşitli siber güvenlik araçlarını, kavramlarını ve tekniklerini güvenle kullanabiliyor olmalısınız.

### 👥 Kimler İçin?

Bu depo şu kişiler için idealdir:

- Giriş seviyesi pozisyonlara veya sertifikalara hazırlanan **siber güvenlik uzmanı adayları**.
- Güvenlik odaklı bir kariyere geçiş yapan **BT profesyonelleri**.
- Bilgisayar bilimi, bilişim sistemleri veya ağ mühendisliği okuyan **öğrenciler**.
- Yapılandırılmış ve kapsamlı bir çalışma planı arayan, **kendi kendine öğrenenler**.
- Güvenli altyapıyı ve tehdit tespitini daha iyi anlamak isteyen **geliştiriciler ve DevOps mühendisleri**.
- Siber güvenliğin gerçek ortamlarda nasıl işlediğini **merak eden herkes**.

Önceden deneyim gerekmez; ancak bilgisayarlara, ağlara veya programlamaya temel düzeyde aşina olmak faydalı olacaktır.

## 🚀 Buradan Başlayın

Planla yeni mi tanıştınız? Önce burayı okuyun, sonra [1. Gün](#gün-1-7-network) bölümüne geçin.

- **Zaman planı:** günde 1-2 saat odaklanarak çalışmayı hedefleyin. Gün numaraları son tarih değil, yol göstericidir; bir konuya daha fazla zaman ayırmanızda sakınca yoktur.
- **Sırayı takip edin:** 1-28. günler (ağ, güvenlik temelleri, Linux) diğer her şeyin üzerine kurulduğu temeldir. Doğrudan hacking bölümüne atlamayın.
- **Sertifikalar isteğe bağlıdır:** Network+ ve Security+ oynatma listeleri ihtiyacınız olan kavramları öğretir. Bu planı takip etmek veya ilk işinizi bulmak için sınavlara girmeniz gerekmez.
- **İlerlemenizi takip edin:** bu depoyu fork'layın (veya planı bir not dosyasına kopyalayın) ve tamamladığınız her günü işaretleyin.
- **Her şey ücretsizdir:** bir site içeriğini ücretli hâle getirirse aynı bölümde veya [`learn.md`](./learn.md) dosyasında listelenen alternatifleri kullanın.
- **Sorularınız mı var, çalışma arkadaşı mı arıyorsunuz?** [GitHub Discussions](https://github.com/farhanashrafdev/90DaysOfCyberSecurity/discussions) bölümünü kullanın. Issues bölümü, bozuk bağlantılar ve içerik düzeltmeleri içindir.
- **Başka bir dil mi tercih ediyorsunuz?** [Çeviriler](#çeviriler) bölümüne bakın.

## Gün 1-7: Network+
- Professor Messer'ın [N10-009 Oynatma Listesi](https://youtube.com/playlist?list=PLG49S3nxzAnl_tQe3kvnmeMid0mjF8Le8&si=3rUsqmrdsNK3izh6)'ndeki videoları izleyin.
- İlgili alıştırma sorularını veya egzersizleri tamamlayın.

## Gün 8-14: Security+

### Professor Messer'ın Serisi Şiddetle Tavsiye Edilir:
- Professor Messer'ın [SY0-701 Oynatma Listesi](https://www.youtube.com/watch?v=KiEptGbnEBc&list=PLG49S3nxzAnl4QDVqK-hOnoqcSKEIDDuv)'ndeki videoları izleyin.

### Kullanabileceğiniz Bir Diğer Alternatif:
- Pete Zerger'ın [SY0-701 Oynatma Listesi](https://www.youtube.com/watch?v=1E7pI7PB4KI&list=PL7XJSuT7Dq_UDJgYoQGIW9viwM5hc4C7n)'ni izleyin.

### Ek Pratik:
- İlgili alıştırma sorularını veya egzersizleri tamamlayın.

## Gün 15-28: Linux
- Linux Journey eğitimlerine göz atın: https://linuxjourney.com/
- Cisco NetAcad'deki Linux Unhatched kursunu tamamlayın: https://www.netacad.com/courses/linux-unhatched
- LabEx'teki tüm uygulamalı Linux laboratuvarlarını tamamlayın: https://labex.io/free-labs/linux


## Gün 29-42: Python
- freeCodeCamp'in [Learn Python - Full Course for Beginners](https://www.youtube.com/watch?v=rfscVS0vtbw) kursunu izleyin (ücretsiz, yaklaşık 4,5 saat)
- Codecademy'nin Learn Python eğitimini tamamlayın (ücretsiz sürüm temelleri kapsar; sonraki dersler abonelik gerektirir): https://codecademy.com/learn/learn-python
- Python.org: https://www.python.org/
- Real Python: https://realpython.com/
- Talk Python to Me: https://talkpython.fm/
- "Learn Python the Hard Way" kitabını okuyun: https://learnpythonthehardway.org
- HackerRank Python: https://www.hackerrank.com/domains/python
- LabEx ile laboratuvarlar üzerinden Python öğrenin: https://labex.io/free-labs/python

### YouTube Kursu:
- https://www.youtube.com/watch?v=egg-GoT5iVk&ab_channel=TheCyberMentor


## Gün 43-56: Trafik Analizi
- Wireshark University kursunu alın: https://www.wireshark.org/#educationalContent
- guru99'daki Wireshark eğitimini takip edin: https://guru99.com/wireshark-tutorial.html
- DanielMiessler sitesindeki TCPdump eğitimini okuyun: https://danielmiessler.com/study/tcpdump/
- Suricata hızlı başlangıç kılavuzunu okuyun: https://docs.suricata.io/en/latest/quickstart.html

### YouTube:
- Yeni başlayanlar için Wireshark eğitim serisi: https://www.youtube.com/watch?v=NjvR4LmwcMU&list=PLBf0hzazHTGPgyxeEj_9LBHiqjtNEjsgt&pp=iAQB
- Suricata Ağ IDS/IPS: https://www.youtube.com/watch?v=S0-vsjhPDN0&pp=ygUhIFN1cmljYXRhIElEUy9JUFMgU3lzdGVtIFR1dG9yaWFs

## Gün 57-63: Git
- Codecademy'nin yeni başlayanlar için Git kursunu tamamlayın: https://codecademy.com/learn/learn-git
- Git Immersion eğitimini takip edin: http://gitimmersion.com
- Try Git'i deneyin: https://try.github.io
- Etkileşimli bir Git CLI simülatörü için [Learn Git Branching](https://learngitbranching.js.org/) sitesini kullanın.

## Gün 64-70: ELK
- Logz.io'daki kapsamlı ELK yığını kılavuzunu takip edin: https://logz.io/learn/complete-guide-elk-stack/
- Resmî belgelerle Elastic Stack'e başlayın: https://www.elastic.co/docs/get-started

## Gün 71-77: Bulut Platformları

## Herhangi birini seçmeniz yeterlidir.

### GCP:
- GCP başlangıç kaynağını keşfedin: https://cloud.google.com/getting-started/
- Google Cloud Platform Belgeleri: https://cloud.google.com/docs/
- Google Cloud Platform Blogu: https://cloud.google.com/blog/
- Google Cloud Platform Topluluğu: https://cloud.google.com/community/
- [Google Cloud Skills Boost](https://www.cloudskillsboost.google) ile uygulamalı görevleri deneyin

### AWS
- AWS Başlangıç Kaynak Merkezi'ni keşfedin: https://aws.amazon.com/getting-started/
- AWS eğitimlerine göz atın: https://aws.amazon.com/tutorials/
- [AWS Cloud Quest](https://aws.amazon.com/training/digital/aws-cloud-quest/) üzerindeki oyunlaştırılmış laboratuvarlarla öğrenin


### Azure
- Azure Fundamentals eğitimini tamamlayın: https://learn.microsoft.com/en-us/training/azure/
- Korumalı alan (sandbox) ortamları sunan [Microsoft Learn Azure laboratuvarlarını](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals/) tamamlayın

## Gün 78-84: Tekrar ve Pratik
- 1-77. günlere geri dönün ve zayıf olduğunuz alanları tekrar edin.
- TryHackMe'deki uygulamalı görevleri tamamlayın: https://tryhackme.com
- Öğrendiklerinizi uygulamak için VirtualBox veya VMware ile bir ev laboratuvarı kurun.
- Ağ, Linux, Python ve güvenlik kavramlarını birleştiren küçük bir proje geliştirmeyi deneyin.

## Gün 85-90: Hacking

- Hack the Box'taki görevleri çözmeyi deneyin: https://hackthebox.com
- Vulnhub'daki zafiyetli makinelerde pratik yapın: https://vulnhub.com
### YouTube:
- Etik Hacking Bölüm 1: https://www.youtube.com/watch?v=3FNYvj2U0HM&ab_channel=TheCyberMentor
- Etik Hacking Bölüm 2: https://www.youtube.com/watch?v=sH4JCwjybGs&ab_channel=TheCyberMentor

## Gün 91-92: Tek Sayfalık Özgeçmiş
- Verilen özgeçmiş şablonunu kullanın: https://bowtiedcyber.substack.com/p/killer-cyber-resume-part-ii
- Siber Güvenlik Özgeçmiş Şablonu: https://www.indeed.com/career-advice/resumes-cover-letters/cybersecurity-resume
- Resume-Now'dan Siber Güvenlik Özgeçmişi: [https://www.resume-now.com/templates/cyber-security-resume](https://www.resume-now.com/cv/templates/data-systems-administration/cyber-security-specialist)
  Bu şablonda özet ve eğitim bölümlerinin yanı sıra beceriler, sertifikalar ve deneyim bölümleri de bulunur. Ayrıca teknik beceriler için bir bölüm içerir.
- Tamamladığınız özgeçmişin bir kopyasını Markdown (`cv.md`) olarak da kaydedin; 93. Gün'de career-ops ile yeniden kullanacaksınız. 15-90. günlerdeki laboratuvarları, CTF odalarını ve projeleri uygulamalı deneyim olarak listeleyin.

## Gün 93-95: Nereye ve Nasıl Başvurulur
- Indeed'de iş arayın: https://indeed.com
- LinkedIn'deki fırsatlara bakın: https://linkedin.com
- CyberSeek'te giriş seviyesi siber güvenlik rollerini ve kariyer yollarını keşfedin: https://www.cyberseek.org/pathway.html

### İş aramanızı career-ops ile yürütün
[career-ops](https://github.com/career-ops-hq/career-ops); Claude Code, Codex, OpenCode, GitHub Copilot CLI veya Antigravity CLI ([ücretsiz katman](https://github.com/career-ops-hq/career-ops/blob/main/docs/FREE_TIER.md), API anahtarı gerekmez) gibi bir yapay zekâ kodlama CLI'ı içinde çalışan ücretsiz ve açık kaynaklı bir iş arama sistemidir. Bir iş ilanının URL'sini yapıştırdığınızda ilanı `cv.md` dosyanızla karşılaştırarak puanlar (1-5), ATS uyumlu ve ilana özel bir PDF oluşturur ve tüm başvurularınızı tek bir yerde takip eder. Sizin yerinize asla başvuru yapmaz; her zaman siz gözden geçirir ve gönderirsiniz.

Herhangi bir yapay zekâ CLI'ını kullanmadan önce `cv.md` dosyanızdaki hassas kişisel verileri (örneğin adres/telefon) çıkarın ve özgeçmiş içeriğinizi yapıştırmadan önce aracın/sağlayıcının gizlilik ve veri saklama ayarlarını inceleyin.

1. **Kurulum (93. Gün):** [Node.js](https://nodejs.org)'i kurun, [kurulum kılavuzuna](https://github.com/career-ops-hq/career-ops/blob/main/docs/SETUP.md) göz atın, ardından `npx @santifer/career-ops init` komutunu çalıştırın. İyi bir güvenlik alışkanlığı: `npx` en son sürümü indirip çalıştırır; bu yüzden çalıştırmadan önce [sürüm notlarını](https://github.com/career-ops-hq/career-ops/releases) kontrol edin (tekrarlanabilir bir kurulum istiyorsanız `@santifer/career-ops@<version>` ile sürümü sabitleyin). Yapay zekâ CLI'ınızı yeni `career-ops` klasöründe açın ve tanıtım sohbetini takip edin. Değerlendirmelerin giriş seviyesi güvenlik işlerine uyması için hedeflediğiniz rolleri belirtin (örneğin *SOC analisti, güvenlik analisti, junior sızma testi uzmanı*).
2. **Değerlendirme (94. Gün):** Indeed veya LinkedIn'de bulduğunuz 10-20 ilanı yapıştırın. Yalnızca 4.0/5 veya üzeri puan alan rollere başvurun; bunu rastgele her yere başvurma aracı olarak değil, bir filtre olarak kullanın.
3. **Başvuru ve hazırlık (95. Gün):** kısa listeniz için ilana özel CV'ler oluşturun, başvurun ve ilk görüşmeden önce STAR hikâyelerinizi hazırlamak için mülakat hazırlık modunu kullanın.



## Çeviriler

- [İngilizce / English](../../README.md)
- [Arapça / العربية](../arabic/README.md)
- [Çince / 中文](../chinese/README.md)
- [Fransızca / Francais](../french/README.md)
- [Hintçe / हिंदी](../hindi/README.md)
- [Portekizce / Portugues](../portuguese/README.md)
- [Rusça / Русский](../russian/README.md)
- [İspanyolca / Espanol](../spanish/README.md)

## 🎉 Katkıda Bulunanlar

90DaysOfCyberSecurity topluluğunun bir parçası olduğunuz için teşekkür ederiz! İçeriğimizi geliştirmeye yardımcı olan herkese minnettarız.

### Katkı Kategorileri:
- **Dokümantasyon**: Çalışma materyallerini ve kılavuzları geliştirin veya bunlara eklemeler yapın.
- **Eğitimler ve Kılavuzlar**: Karmaşık kavramları açıklayan eğitimler oluşturun veya mevcutları geliştirin.
- **Önerilen Kaynaklar**: Faydalı araçlar, makaleler, kitaplar veya başka kaynaklar önerin.
- **Fikirler / Konular**: Öğrenme materyallerine eklenecek yeni konular önerin.
- **İnceleme ve Geri Bildirim**: Mevcut materyaller hakkında geri bildirim verin ve iyileştirmeler önerin.
- **Topluluk Desteği**: Tartışmalarda veya issue'larda soruları yanıtlayın ve başkalarına yardımcı olun.
- **Testler ve Sınavlar**: Öğrenme ilerlemesini ölçmek için kısa sınavlar, görevler veya testler ekleyin.
- **Gerçek Dünya Uygulamaları**: Siber güvenlik uygulamalarından gerçek hayat örnekleri veya vaka çalışmaları paylaşın.
- **Mentorluk**: Çalışma tavsiyeleri ve ipuçlarıyla ya da çalışma oturumları düzenleyerek başkalarına yardımcı olun.

Harika çalışmaları için tüm katkıda bulunanlara teşekkür ederiz! 🎉



<a id="contributors-"></a>
## Katkıda Bulunan Kişiler ✨

Bu harika insanlara teşekkürler ([emoji anahtarı](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/farhanashrafdev"><img src="https://avatars.githubusercontent.com/u/53370109?v=4?s=100" width="100px;" alt="Farhan Ashraf"/><br /><sub><b>Farhan Ashraf</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=farhanashrafdev" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Wanderer479"><img src="https://avatars.githubusercontent.com/u/189002484?v=4?s=100" width="100px;" alt="Wanderer479"/><br /><sub><b>Wanderer479</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=Wanderer479" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/MahadMuhammad"><img src="https://avatars.githubusercontent.com/u/95980383?v=4?s=100" width="100px;" alt="Muhammad Mahad"/><br /><sub><b>Muhammad Mahad</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=MahadMuhammad" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/andreluis-oliveira"><img src="https://avatars.githubusercontent.com/u/53203742?v=4?s=100" width="100px;" alt="André Oliveira"/><br /><sub><b>André Oliveira</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=andreluis-oliveira" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ArbenP"><img src="https://avatars.githubusercontent.com/u/62248907?v=4?s=100" width="100px;" alt="arbenp"/><br /><sub><b>arbenp</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=ArbenP" title="Documentation">📖</a> <a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/issues?q=author%3AArbenP" title="Bug reports">🐛</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/paduh"><img src="https://avatars.githubusercontent.com/u/20698595?v=4?s=100" width="100px;" alt="paduh"/><br /><sub><b>paduh</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=paduh" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/emmanuel-ferdman"><img src="https://avatars.githubusercontent.com/u/35470921?v=4?s=100" width="100px;" alt="Emmanuel Ferdman"/><br /><sub><b>Emmanuel Ferdman</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/issues?q=author%3Aemmanuel-ferdman" title="Bug reports">🐛</a> <a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=emmanuel-ferdman" title="Documentation">📖</a></td>
    </tr>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/king-tri-ton"><img src="https://avatars.githubusercontent.com/u/53092931?v=4?s=100" width="100px;" alt="King Triton"/><br /><sub><b>King Triton</b></sub></a><br /><a href="https://github.com/farhanashrafdev/90DaysOfCyberSecurity/commits?author=king-tri-ton" title="Documentation">📖</a> <a href="#translation-king-tri-ton" title="Translation">🌍</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/mradil04"><img src="https://avatars.githubusercontent.com/u/199904212?v=4?s=100" width="100px;" alt="Mr"/><br /><sub><b>Mr</b></sub></a><br /><a href="#design-mradil04" title="Design">🎨</a> <a href="#example-mradil04" title="Examples">💡</a></td>
      <td align="center" valign="top" width="14.28%"><a href="http://parthmane.com"><img src="https://avatars.githubusercontent.com/u/254688267?v=4?s=100" width="100px;" alt="Parth Dinesh Mane"/><br /><sub><b>Parth Dinesh Mane</b></sub></a><br /><a href="#question-cicada4O4" title="Answering Questions">💬</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/LUser-12"><img src="https://avatars.githubusercontent.com/u/183823828?v=4?s=100" width="100px;" alt="LUser-12"/><br /><sub><b>LUser-12</b></sub></a><br /><a href="#ideas-LUser-12" title="Ideas, Planning, & Feedback">🤔</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

Bu proje [all-contributors](https://github.com/all-contributors/all-contributors) belirtimini takip eder. Her türlü katkıya açığız!

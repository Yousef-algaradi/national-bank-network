<div align="center">

# شبكة البنك التجاري الوطني | National Commercial Bank Network

**تصميم شبكة بنكية كاملة في Cisco Packet Tracer 8.2** — 20 جهازاً، 22 كابلاً، كل شيء متصل ومُعدّ.

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer%208.2-1BA0D7?logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/OSPF-Area%200-183D32)
![VLAN](https://img.shields.io/badge/VLAN-ROAS-C99B52)

</div>

## التصميم

- 3 راوترات Cisco 2911 (المقر، الفرع، مركز بيانات الخزنة) و4 سويتشات Cisco 2960
- VLANs للأقسام مع Router-on-a-Stick، وLACP Port-Channel، ورابط STP احتياطي
- OSPF عملية 20 مع IPv6 Dual-Stack وOSPFv3
- خادم DHCP مركزي (8 مجمعات) وDNS وخادم ويب وكاميرات CCTV وهاتف VoIP على VLAN صوتية
- ACLs: SSH من VLAN الإدارة فقط، وعزل الضيوف والصرافين

## الملفات

- `National_Commercial_Bank_FINAL_Fixed.pkt` — المشروع النهائي، افتحه في Packet Tracer 8.2 وانتظر دقيقة للتقارب
- تقرير المشروع PDF بالعربية (9 صفحات) فيه الهيكلية والعناوين وبيانات الدخول واختبارات القبول

## اختبار سريع

1. كل الوصلات خضراء عدا رابط STP الاحتياطي العنبري (مقصود)
2. من أي PC: `ipconfig` يعرض عنوان DHCP، و`ping` للبوابة وللخادم ينجح
3. `ping ebank.ncb.bank.local` يثبت عمل DNS

<div align="center">من منتجات <b>يوسف</b> · Yousef Al-Garadi</div>

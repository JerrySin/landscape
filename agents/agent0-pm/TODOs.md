@@pm 将当前项目上传到github仓库，以下是github的quick setup，请参考
Quick setup — if you’ve done this kind of thing before
or	
https://github.com/JerrySin/landscape.git
Get started by creating a new file or uploading an existing file. We recommend every repository include a README, LICENSE, and .gitignore.

…or create a new repository on the command line
echo "# landscape" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/JerrySin/landscape.git
git push -u origin main
…or push an existing repository from the command line
git remote add origin https://github.com/JerrySin/landscape.git
git branch -M main
git push -u origin main

@@designer, @@seo landing-page-service.md这个页面就是针对landing page的，所以需要去掉导航，强化单一CTA，与SEO页功能不同

@@designer, 可以开始设计Logo，字体，色调和应用的CI和VI了，按照CI (Corporate Identity) and VI (Visual Identity) 的行业顶级要求提交最终的设计稿，不要单纯的文字稿，要可编辑的源文件AI或SVG等格式

- [x] @@designer, @@seo landing-page-service.md的url是否需要跟推广的campaign保持一致？→ 参见下方分析：建议有机页用SEO URL，paid campaign另建专属 landing page或用UTM参数跟踪

---
|页面类型 | URL策略	| 原因 |
|---|---|---|
|有机SEO页 (/en/ottawa/interlock) | 保持现有结构 |地区+服务架构对 Local Pack 最优，Google Business Profile 链接到此页|
|Paid Campaign 落地页 | 另建 /lp/interlock-ottawa 或同 URL 加 UTM | 广告页需去掉导航（减少跳出）、强化单一 CTA，与 SEO 页功能不同|
|UTM 追踪 | 统一用 ?utm_source=google&utm_medium=cpc&utm_campaign=interlock-ott | 在同一 URL 上区分有机 vs paid 流量，无需重复内容|
---

- [x] 让@@designer正式开始工作 → 完成 `brand-kit/colors.md`, `brand-kit/typography.md`, `wireframes/homepage.md`

- [x] @@designer 增加landing page的wireframes，包括form(quote form, contact form)的wireframes → 已建 `wireframes/landing-page-service.md`, `wireframes/form-quote.md`, `wireframes/form-contact.md`

- [x] 让@@designer先参考screenshots的风格，总结出网站的风格，色调，字体，布局等 → 已创建 `agent2-designer/design-system.md`

- [x] @@seo breadcrumb.json 网站架构需要考虑浏览者的路径，先按地区分，再按服务分，另外还需要考虑多语言的策略 → 已更新 `breadcrumb.json-ld` 加入 /语言/地区/服务 架构

- [x] @@sales pricing-guide.md 在此基础上，我需要一份更详细的材料清单（不考虑品牌），包括石材、木材、植物、沙土、碎石、人工草皮等的细分类别，行业叫法，以及它们的成本。

- [x] @@seo 启动schema templates 的创建，包括local-business.json, faq-page.json, service.json, breadcrumb.json
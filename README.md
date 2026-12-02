<div align="center">

# Lĩnh Nam Group

**Hệ sinh thái kinh tế xanh, thông minh, bền vững — gắn kết văn hoá bản sắc Việt**
*A green, smart and sustainable economic ecosystem rooted in Vietnamese culture*

[linhnam.vn](https://linhnam.vn) · [we@linhnam.vn](mailto:we@linhnam.vn) · [Status](https://linhnam-group.github.io/status/) · [Nhật ký phát hành / Changelog](CHANGELOG.md)

<sub>Tiếng Việt · [English](#english) · [中文](#中文) · [Русский](#русский) · [한국어](#한국어)</sub>

</div>

---

## Chúng tôi xây dựng gì

Đội công nghệ của Lĩnh Nam Group xây và vận hành nền tảng số cho các đơn vị thành viên. Các lĩnh vực gồm: hạ tầng an sinh, du thuyền, fintech, F&B, công nghệ và thương mại.

- **ERP đa đơn vị** — một hệ thống chung cho định danh tổ chức và con người, nội dung, khách hàng, tài chính và điều hành. Các website lấy dữ liệu từ đây, nên số liệu chỉ cần nhập một lần.
- **Website đa ngôn ngữ** — mọi trang công khai có đủ 5 thứ tiếng: Việt, Anh, Trung, Nga, Hàn.
- **API và máy chủ MCP** — cung cấp dữ liệu cho website, ứng dụng và trợ lý AI nội bộ, có phân quyền theo vai trò và theo đơn vị.

## Sản phẩm đang chạy

| Trang | Mô tả |
|---|---|
| [linhnam.vn](https://linhnam.vn) | Cổng thông tin Lĩnh Nam Group |
| [cdrestop.com](https://cdrestop.com) | CD Restop — mạng lưới điểm dừng chân an sinh |
| [cdrestop.io](https://cdrestop.io) | Bản đồ mạng lưới điểm dừng chân CD Restop, dữ liệu trực tiếp từ ERP |
| [vnyc.io](https://vnyc.io) | Vietnam Yacht Cruise — nền tảng đặt chỗ du thuyền (beta) |
| [timeszones.space](https://timeszones.space) | Times Zones — coworking và hạ tầng đổi mới sáng tạo tại TP.HCM |
| [linhnam.store](https://linhnam.store) | Lĩnh Nam Trading — thương mại xuất nhập khẩu, phân phối đa kênh |
| [linhnamcosmos.capital](https://linhnamcosmos.capital) | Lĩnh Nam Cosmos — kiến tạo và thương mại hoá IP văn hoá Việt Nam |
| [masterclub.capital](https://masterclub.capital) | The Master Club — câu lạc bộ nhà đầu tư do FUDUBANK vận hành |

Trạng thái hoạt động của các trang trên được đo tự động mỗi 5 phút và công khai tại [linhnam-group.github.io/status](https://linhnam-group.github.io/status/).

## Đồng hành và tài trợ

Dự án đang kêu gọi đồng hành là **CD Restop** — mạng lưới điểm dừng chân an sinh. Nền tảng số mô tả ở trang này (ERP, API, website 5 ngôn ngữ, bản đồ mạng lưới) là phần hạ tầng công nghệ phía sau dự án đó.

| Bạn là | Xem tại | Liên hệ |
|---|---|---|
| Nhà tài trợ (chủ đất, nhãn hàng, tổ chức xã hội, tổ chức tài chính) | [cdrestop.com/vi/sponsors](https://cdrestop.com/vi/sponsors/) | [partners@cdrestop.com](mailto:partners@cdrestop.com) |
| Nhà đầu tư | [cdrestop.com/vi/investors](https://cdrestop.com/vi/investors/) | [invest@cdrestop.com](mailto:invest@cdrestop.com) |
| Đối tác chiến lược | [cdrestop.com/vi/partners](https://cdrestop.com/vi/partners/) | [partner@cdrestop.com](mailto:partner@cdrestop.com) |
| Hợp tác với các đơn vị khác của tập đoàn | [linhnam.vn](https://linhnam.vn) | [we@linhnam.vn](mailto:we@linhnam.vn) |

Mức đồng hành, quyền lợi và hồ sơ chi tiết được trao đổi trực tiếp, không công bố trên GitHub. Chúng tôi không nhận tài trợ qua GitHub Sponsors.

## Công nghệ

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Express.js` · `PostgreSQL` · `pgvector` · `Redis` · `Docker` · `nginx` · `Eleventy` · `GitHub Actions`

## Cách chúng tôi làm

- **Dữ liệu thật.** Không bịa số liệu, nhân sự hay đối tác. Đối tác chỉ được nêu khi đã ký kết.
- **Đủ 5 ngôn ngữ** cho mọi nội dung công khai.
- **Bảo mật từ đầu.** Phân quyền đặt ở API, không chỉ ở giao diện. Không có bí mật nào nằm trong mã nguồn. Phụ thuộc được quét lỗ hổng thường xuyên.
- **Đặc tả trước, mã sau.** Việc lớn đều đi qua spec → plan → tasks. Mỗi lần triển khai đều có sao lưu, kiểm sau triển khai và đường khôi phục.

Mã nguồn các hệ thống đang chạy được giữ ở chế độ riêng tư. Những gì đã đưa vào hoạt động được ghi theo ngày ở [Nhật ký phát hành](CHANGELOG.md).

---

<a id="english"></a>

## English

The Lĩnh Nam Group technology team builds and runs the digital platform behind the group's member businesses in social infrastructure, yachting, fintech, F&B, technology and trading.

- **Multi-entity ERP**: a single source of truth for organisations, people, content, CRM, finance and operations. The websites read from it.
- **Multilingual websites**: every public page ships in Vietnamese, English, Chinese, Russian and Korean.
- **API and MCP server**: serves websites, apps and internal AI assistants, with role- and entity-based access control.

**How we work:** real data only (partners are named only once signed); five languages for public content; security first, with authorisation enforced in the API, no secrets in code and regular dependency scanning; and spec before code, with a backup, a post-deploy check and a rollback path for every deployment.

**Changelog.** What we have shipped, by date: [CHANGELOG.md](CHANGELOG.md#english).

**Live status.** Uptime of these sites is measured every 5 minutes and published at [linhnam-group.github.io/status](https://linhnam-group.github.io/status/).

**Sponsorship and partnership.** The project currently seeking sponsors is **CD Restop**, a network of social-welfare rest stops; the platform described here is the technology behind it. Sponsors: [cdrestop.com/en/sponsors](https://cdrestop.com/en/sponsors/) · [partners@cdrestop.com](mailto:partners@cdrestop.com). Investors: [cdrestop.com/en/investors](https://cdrestop.com/en/investors/) · [invest@cdrestop.com](mailto:invest@cdrestop.com). Strategic partners: [cdrestop.com/en/partners](https://cdrestop.com/en/partners/). Terms and documents are shared directly, not on GitHub. We do not take funding through GitHub Sponsors.

Production source code is kept private. Contact: [we@linhnam.vn](mailto:we@linhnam.vn) · [linhnam.vn](https://linhnam.vn/en/)

<a id="中文"></a>
<details>
<summary><b>中文</b></summary>

岭南集团（Lĩnh Nam Group）是一个绿色、智能、可持续的经济生态系统，根植于越南文化特色。技术团队为集团各成员企业构建并运营数字平台，业务涵盖民生基础设施、游艇、金融科技、餐饮、科技与贸易：

- **多实体 ERP**：统一管理组织、人员、内容、客户、财务与运营，各网站从中读取数据。
- **多语言网站**：所有公开页面提供越南语、英语、中文、俄语和韩语。
- **API 与 MCP 服务器**：为网站、应用及内部 AI 助手提供数据，按角色与单位进行权限控制。

赞助与合作：[cdrestop.com/zh/sponsors](https://cdrestop.com/zh/sponsors/) · 投资者：[cdrestop.com/zh/investors](https://cdrestop.com/zh/investors/)

更新日志：[CHANGELOG.md](CHANGELOG.md#中文)

联系方式：[we@linhnam.vn](mailto:we@linhnam.vn) · [linhnam.vn](https://linhnam.vn/zh/)
</details>

<a id="русский"></a>
<details>
<summary><b>Русский</b></summary>

Lĩnh Nam Group — зелёная, умная и устойчивая экономическая экосистема, укоренённая во вьетнамской культуре. Техническая команда создаёт и сопровождает цифровую платформу для компаний группы: социальная инфраструктура, яхты, финтех, F&B, технологии и торговля.

- **ERP для нескольких компаний**: единый источник данных об организациях, людях, контенте, клиентах, финансах и операциях. Из него берут данные сайты группы.
- **Многоязычные сайты**: каждая публичная страница доступна на вьетнамском, английском, китайском, русском и корейском.
- **API и MCP-сервер**: обслуживают сайты, приложения и внутренних ИИ-ассистентов с разграничением доступа по ролям и компаниям.

Спонсорам и партнёрам: [cdrestop.com/ru/sponsors](https://cdrestop.com/ru/sponsors/) · Инвесторам: [cdrestop.com/ru/investors](https://cdrestop.com/ru/investors/)

Журнал изменений: [CHANGELOG.md](CHANGELOG.md#русский)

Контакты: [we@linhnam.vn](mailto:we@linhnam.vn) · [linhnam.vn](https://linhnam.vn/ru/)
</details>

<a id="한국어"></a>
<details>
<summary><b>한국어</b></summary>

Lĩnh Nam Group은 베트남 고유의 문화에 뿌리를 둔 친환경·스마트·지속가능 경제 생태계입니다. 기술팀은 그룹 계열사의 디지털 플랫폼을 구축하고 운영합니다. 대상 분야는 사회 인프라, 요트, 핀테크, F&B, 기술, 무역입니다.

- **다법인 ERP**: 조직·인력·콘텐츠·고객·재무·운영 데이터를 한곳에서 관리하며, 웹사이트들이 이 데이터를 사용합니다.
- **다국어 웹사이트**: 모든 공개 페이지를 베트남어·영어·중국어·러시아어·한국어로 제공합니다.
- **API 및 MCP 서버**: 웹사이트, 앱, 사내 AI 어시스턴트에 데이터를 제공하며 역할과 법인 단위로 접근을 통제합니다.

후원 및 협력: [cdrestop.com/ko/sponsors](https://cdrestop.com/ko/sponsors/) · 투자자: [cdrestop.com/ko/investors](https://cdrestop.com/ko/investors/)

변경 기록: [CHANGELOG.md](CHANGELOG.md#한국어)

연락처: [we@linhnam.vn](mailto:we@linhnam.vn) · [linhnam.vn](https://linhnam.vn/ko/)
</details>

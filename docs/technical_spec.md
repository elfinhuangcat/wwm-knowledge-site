# Technical Specifications
## Structure Specs
`<lang>/<main-feature>/<page>/<sub-page>` should be the path pattern of each page. `<page>` and `<sub-page>` may not be defined for all features. By default index.html route to checklist page.

- For example, a Simplified Chinese version of checklist (including limited-time, daily, weekly/monthly) path is: `zh-Hans/checklist` (we do not need subpage for this feature).
- For example, an English version of 不可错过/河西五色琉璃彩 path is: `en/no-miss/hexi-glazed-tiles`.

Here is the structure by layers (language not included), with example pages included:

- `checklist.html` (日课周修)
- `no-miss` （不可错过）
  - hexi-glazed-tiles.html
  - merchants.html
- `guild` （百业101）
  - activity-guide.html
  - perk-guide.html
- `wiki` (百科查阅)
  - develop (养成攻略)
    - divinecraft.html (天工知识)
    - stores-must-buy.html (每周必买)
    - energy-well-spent.html (心力消耗策略)
  - farm (护肝攻略)
    - fire-oil-farming.html
    - mohist-blueprint.html
  - jianghu (玩转江湖)
    - trading-guide.html

In the future, when adding any new page, the owner should be prompted to support page path name.
## Language Specs
- The website should be able to extend to multi-lang. 
  - zh-Hans: Simplified Chinese. 
  - zh-Hant: Traditional Chinese. We are not ready to support it.
  - en: English. We are not ready to support it.

## Feature Specs
Each following section describe main feature's specification.
### 日课周修 specifications
- They should be displayed in the same page as 3 tabular checklist. They should be sortable/filterable tables with check mark enabled for users to check an activity as completed for today / this week / this month.
  - 3 Tabular checklist:
    - Limited time events
    - Daily
    - Weekly & monthly
- For limited time activities:
  - Their completion status reset rule is in the column "Completion Status Reset".
  - Please have a new column called "截止日期" and the expiration date of the event should be highlighted in this column.
  - The owner will maintain the source data, but if the owner forget to remove a limited time activity row after its expiration datetime, the website should hide it.
- Users should be able to sort the table by Goals:
  - Goals:
    - 角色养成
    - PVP养成
    - 外观收集
  - For example, if I choose to sort the table by "外观收集", then the column “优先级” should display the data come from 外观收集优先度.
- Users should be able to sort the table by following categories:
  - 优先级 
    - This 优先级 is the value of selected goal. For exmaple, if the user chose the goal "角色养成", this value should come from "角色养成优先级".
    - By default should be displayed as descending order:
      - 高 (High)
      - 中 (Medium)
      - 低 (Low)
      - 极低 (Very low)
  - 单次花费时间
    - By default should be sorted into ascending order:
      - 极低
      - 低
      - 中
      - 高
      - 不定，通常久
    - The time annotated to the level can be displayed in a grey color while the level itself should be more explicit.
  - 活动类别
- Users should be able to filter the table by inputting reward item they desire in a text input box. Please provide the following quick, frequently used terms under the text input box for them to quickly search without typing:
  - 心法
  - 长鸣玉
  - 装备
  - 通宝
  - 外观
  - 袅袅之音
  - 武学
  - 奇术
- Each table should by default be displayed with a sorted order by the following order:
    - Incompleted activities first
    - 优先度 in descending order
    - 活动类别
- Activities can have multiple rewards.
- Users can mark activities completed and choose to hide completed activities.
- Users can sort by activity completion status.
- Monthly/daily/weekly completion resets:
  - Monthly activity status should be reset on the 1st day of a month, 5AM in Beijing timezone.
  - Weekly activity status reset on each Monday 5AM, Beijing timezone.
  - Daily activity status reset on each day 5AM, Beijing timezone.
- UX details on sorters and filters:
  - The "Goal" selection should be displayed above the checklist tables, and have a tool tip indicating the priority will be sorted by the selected goal. This selector should not be visually same as other filter/sorter as it is a different function.
  - Display the following sorters and filters also above the tables:
    - Priority "优先级" (filter)
    - Filter by reward
    - Toggle to hide or show completed tasks.
  - In the tables, allow sorting following columns by adding sort icon next to column name:
    - 类别
    - 优先级
    - 用时
    - Completion status
# VM insights

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Content Index](../content/content-index.md)

---

Gain rich insight into your organization's virtual machines from Azure Monitor, which analyzes and correlates data in your VM network. 
You will get visibility on your VM parameters and behavior, and will be able to trace sent and received data. 
Identify malicious attackers and their targets, and drill down into the protocols, source and destination IP addresses,  countries, and ports the attacks occur across.

| Attribute | Value |
|:----------|:------|
| **Type** | Workbook |
| **Solution** | GitHub Only |
| **Content Version** | `1.3.0` |
| **Source** | [View on GitHub](https://github.com/Azure/Azure-Sentinel/blob/master/Workbooks/VirtualMachinesInsights.json) |

## Workbook Catalog Metadata

| Attribute | Value |
|:----------|:------|
| **Catalog Key** | VirtualMachinesInsightsWorkbook |
| **Title** | VM insights |
| **Provider** | Microsoft |
| **Version** | 1.3.0 |
| **Data Type Dependencies** | VMConnection, ServiceMapComputer_CL, ServiceMapProcess_CL |
| **Logo** | azurevirtualmachine_logo.svg |
| **Preview Images** | VMInsightBlack1.png, VMInsightWhite1.png |

## Tables Used

This content item queries data from the following tables:

| Table | Selection Criteria | Transformations | Ingestion API | Lake-Only |
|:------|:-------------|:---------------:|:-------------:|:---------:|
| [`VMConnection`](../tables/vmconnection.md) | `Computer in "ADE-Linux1,ADE-Linux2,DockerTest,FortiCEF,FortiWin,LoginTest,PaloAltoEF,Romeo-GoldenBox,TianderCEF,WIN01,mor-dns-test"`<br>`Direction == "inbound"` | ✗ | ✗ | ✗ |

---

**Browse:** [🏠](../README.md) · [Solutions](../solutions-index.md) · [Connectors](../connectors-index.md) · [Methods](../methods-index.md) · [Tables](../tables-index.md) · [Content](../content/content-index.md) · [Parsers](../parsers/parsers-index.md) · [ASIM Parsers](../asim/asim-index.md) · [ASIM Products](../asim/asim-products-index.md) · [ASIM Schemas](https://oshezaf.github.io/sentinelninja/asim-browser.html) · [Logic Apps](../logic-apps/logic-apps-index.md) · [📊](../statistics.md)

↑ [Back to Workbooks](workbooks.md)


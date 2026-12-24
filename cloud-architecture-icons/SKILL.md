---
name: cloud-architecture-icons
description: Draws Microsoft Azure and Google Cloud architecture diagrams with each vendor's official icon sets, in draw.io (diagrams.net) or D2 - gets the current icon packages from the vendor, picks the right service icons, groups resources by subscription, resource group, project, region, VNet or VPC, labels data flows, and exports SVG or PNG. Use when the user asks for an Azure architecture diagram, a GCP or Google Cloud architecture diagram, official cloud icons, a draw.io cloud diagram, or a D2 diagram with cloud service icons.
---

# Cloud Architecture Diagrams with Official Icons (Azure, Google Cloud)

Produce architecture diagrams that use each vendor's current official icons and follow the grouping people expect for that cloud.

## When to use

- Azure or Google Cloud architecture diagrams for design docs, reviews, proposals or runbooks.
- Replacing generic boxes with official service icons.

## When not to use

- AWS diagrams: same method, but use the AWS Architecture Icons package and its own grouping rules.
- Sequence or data-model diagrams: icons do not help there.

## Before you start

- The list of components and how they connect (from the user, Terraform or Bicep files, or a resource export). Ask for anything missing: regions, networks, identity, data stores.
- The tool: draw.io (desktop app or diagrams.net) for hand layout, D2 for diagrams kept as code.
- The audience: executives need fewer boxes; engineers need networks, ports and identities.
- Do not upload private architecture details to online services the user has not approved; prefer the draw.io desktop app and local D2.

## Get the official icons

- **Azure:** the "Azure architecture icons" page on Microsoft Learn offers a downloadable SVG set. Read the terms of use on that page (they restrict altering the icons).
- **Google Cloud:** the "Google Cloud icons" page on cloud.google.com offers the official product icons and diagramming resources. Read the usage guidelines on that page.
- Icon sets are revised often and service names change. Always download the current set rather than reusing an old copy, and check the icon file name matches the current service name.

## Workflow: draw.io

1. Open the shape libraries: More Shapes (bottom of the left panel), then enable the Azure and Google Cloud libraries. Library names differ between draw.io versions; search the shape panel for the service name to confirm the icon is current.
2. Or use the downloaded vendor SVGs directly: drag the files onto the canvas, or create a custom library (File > New Library) and add the SVGs so the team reuses the same set.
3. Build the grouping first, then place icons inside:
   - Azure: Tenant / Management group > Subscription > Resource group > Region > Virtual network > Subnet.
   - Google Cloud: Organization > Folder > Project > Region > VPC network > Subnet; zones inside a region where it matters.
4. Connect with arrows that carry a label for protocol or purpose (`HTTPS 443`, `Private endpoint`, `Pub/Sub push`). Use one arrow style for data flow and a dashed style for control or management traffic; add a legend.
5. Export: File > Export as > SVG (with "Include a copy of my diagram" so it stays editable) or PNG at 2x scale for slides.

## Workflow: D2

1. Point `icon` at the vendor SVG files saved in the repo:
   ```
   direction: right
   azure: Azure subscription {
     rg: rg-web-prod {
       appgw: Application Gateway {icon: ./icons/azure/application-gateway.svg}
       app: App Service {icon: ./icons/azure/app-service.svg}
       sql: Azure SQL Database {icon: ./icons/azure/sql-database.svg; shape: image}
       appgw -> app: HTTPS
       app -> sql: Private endpoint
     }
   }
   ```
   Use the file names from the downloaded package; the names above are placeholders. `shape: image` shows the icon alone without a box.
2. Render locally: `d2 diagram.d2 diagram.svg`. Check the D2 docs on icons for how local images are bundled into the output.
3. Prefer local vendor files over third-party icon mirrors so the icons are the official current versions.

## Layout rules that read well

- Flow left to right or top to bottom: users, edge, compute, data, then shared services (identity, monitoring) along one side.
- One icon per logical component; show scale-out as a label ("x3", "autoscale 2-10") rather than repeated icons.
- Label every icon with the service name and, if useful, the resource name.
- Keep icon size uniform; do not recolor, crop or stretch vendor icons.
- Show trust boundaries (internet, VNet or VPC, on-premises) as containers.

## Checks / Common mistakes

- Retired or renamed services (old names still appear in older icon packs). Cross-check the product name on the vendor's product page.
- Mixing icon generations or vendors' styles in one diagram.
- Missing identity and secrets flow (Entra ID or IAM, Key Vault or Secret Manager) when the diagram is for a security review.
- Arrows without labels or direction.
- Exported PNG too small to read on a slide: export at 2x or use SVG.

## Output

The editable source (`.drawio` file or `.d2` file plus the icon folder), the exported SVG or PNG, and a short list of components shown with any assumptions you made about the architecture.

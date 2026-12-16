# HSE BC international network concept

Open `index.html` in a browser. This is a local, dependency-free prototype for discussing the platform with partners and designers. All organizations, people, stories and events are fictional examples. It does not create accounts, verify people, send requests or publish online.

## Walkthrough

1. The home page opens directly to **Organizations**. Search and combine filters; remove applied filters individually. On mobile, use the **Filters** button.
2. Open a club card to see its public profile, president and team roles, activities and related stories. Contacts are locked for guests.
3. Choose **Club account → Verify a club representative**. Complete the demo form. The account then shows a pending status.
4. Click **Simulate approval in this demo** to view the verified state. This does not perform real verification.
5. In the club account, edit a profile, write a story, open the contact directory and draft a specific introduction to another club. Drafts and stories exist only while the page remains open.
6. Calendar has a month grid, day selection, month navigation and six illustrative events dated in January–February 2027. Stories are public. Publishing requires the simulated verified state.

The layout adapts at 1100, 760 and 520 CSS pixels. On narrow screens, the club cards become a single column, filters open in a bottom sheet, and the calendar shows event markers with a selected-day agenda below the grid.

## Product rationale

The first screen prioritises finding a relevant community over explaining the full vision. The most useful primary filters are country, topic, collaboration format, working language and current openness to collaboration. Community size and verification status are secondary. The filter panel shows the result count and removable active conditions, following [NN/g's guidance on filters](https://www.nngroup.com/articles/applying-filters/) and [Baymard's research on applied-filter visibility](https://baymard.com/research-articles/how-to-design-applied-filters).

The [CJM and product structure](CJM_and_product_structure.md) describe the access model, first-user journey, mobile behavior and questions to validate with real clubs.

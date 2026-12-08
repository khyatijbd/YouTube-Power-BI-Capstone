# Global YouTube Statistics | Power BI Capstone

Two report pages analyze a 2023 snapshot of 995 YouTube channels. Open `YouTubeAnalytics.pbip` in Power BI Desktop after extracting the full folder. The cleaned data is embedded in the semantic model for portability. Use Refresh if the model opens without data. The supplied CSV is the readable copy of the imported data.

## Results

| Metric | Result |
|---|---:|
| Maximum uploads | 301,308 |
| Minimum valid video view rank | 1 |
| Average last-30-day views | 175,610,285 |
| Total uploads | 9,141,190 |

The 30-day average excludes 56 missing values and retains recorded zeros. The uploads chart uses the strict condition uploads > 200,000. The calculated column `Viewed by Subscriber` divides lifetime views by subscribers per channel. The channel-type table shows total views divided by total subscribers for the selected type. Median channel-type rank is used to summarize typical rank, where smaller values mean a higher ranking.

ABP NEWS led upload volume. Music and Entertainment each had more than 5.1 billion summed subscriber counts. These totals can count the same person across channels. Use this snapshot to shortlist peers by category, then compare recent channel-level performance and validate any recommendations using current watch time and retention data.

## Submission status

- The editable Power BI project uses a bar chart and treemap for channel-type rank and category subscribers. The companion PDF includes the requested radar chart and packed bubbles.
- The project definitions were authored outside Power BI Desktop and have not been opened or tested in the Windows application.
- The companion PDF is a local analytical summary. For tasks 13–15, publish from Power BI Desktop to an authorized Power BI Service workspace, pin the Maximum Uploads card, Average 30-Day Views card and category subscribers visual to a dashboard, then export the report from the Service as PDF or PowerPoint.

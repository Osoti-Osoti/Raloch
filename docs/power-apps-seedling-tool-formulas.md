# Power Apps Formulas for the Seedling Monitoring Tool

These formulas are starter patterns for a Power Apps canvas app that collects daily seedling potted and sold data by species with offline support.

Adjust control names and data source names to match the final app.

## 1. App OnStart

```powerfx
Set(varUserEmail, User().Email);
Set(varUserName, User().FullName);
Set(varOrganization, "Vi Agroforestry");
Set(varDefaultCounty, "Trans Nzoia");
Set(varDefaultTown, "Kitale");

LoadData(colDraftReports, "seedling_draft_reports", true);
LoadData(colDraftActivities, "seedling_draft_activities", true);
LoadData(colPendingSync, "seedling_pending_sync", true);

If(
    Connection.Connected,
    ClearCollect(colSpecies, Filter(Species, Active = true));
    SaveData(colSpecies, "seedling_species")
,
    LoadData(colSpecies, "seedling_species", true)
);
```

## 2. Start a New Report

Use this on the **New Report** button.

```powerfx
Set(varReportId, GUID());

ClearCollect(
    colCurrentReport,
    {
        ReportId: varReportId,
        ReportDate: Today(),
        OfficerEmail: varUserEmail,
        OfficerName: varUserName,
        Organization: varOrganization,
        County: varDefaultCounty,
        LocationTown: varDefaultTown,
        NurseryName: Blank(),
        ActivityType: Blank(),
        Latitude: Blank(),
        Longitude: Blank(),
        GpsAccuracyMeters: Blank(),
        Notes: Blank(),
        SyncStatus: "Draft",
        CreatedOnDevice: Now()
    }
);

Clear(colPottedItems);
Clear(colSoldItems);
Navigate(scrDailyReport);
```

## 3. Skip Logic with Visible Properties

Set the potted section or screen visibility to:

```powerfx
drpActivityType.Selected.Value in ["Potted", "Both"]
```

Set the sold section or screen visibility to:

```powerfx
drpActivityType.Selected.Value in ["Sold", "Both"]
```

Set buyer name visibility to:

```powerfx
drpBuyerType.Selected.Value in [
    "Farmer group",
    "Institution",
    "NGO/project",
    "Other named buyer"
]
```

Set amount received visibility to:

```powerfx
tglTrackRevenue.Value
```

## 4. Required Field Validation

Use this before saving or submitting.

```powerfx
Set(
    varValidationMessage,
    If(
        IsBlank(datReportDate.SelectedDate),
        "Report date is required.",
        IsBlank(txtNurseryName.Text),
        "Nursery or sales point name is required.",
        IsBlank(drpActivityType.Selected.Value),
        "Activity type is required.",
        IsBlank(varLatitude) || IsBlank(varLongitude),
        "GPS coordinates are required.",
        drpActivityType.Selected.Value in ["Potted", "Both"] && CountRows(colPottedItems) = 0,
        "Add at least one potted seedling species.",
        drpActivityType.Selected.Value in ["Sold", "Both"] && CountRows(colSoldItems) = 0,
        "Add at least one sold seedling species.",
        CountRows(Filter(colPottedItems, IsBlank(Species) || Quantity <= 0)) > 0,
        "Each potted species must have a species name and quantity greater than zero.",
        CountRows(Filter(colSoldItems, IsBlank(Species) || Quantity <= 0 || IsBlank(BuyerType))) > 0,
        "Each sold species must have a species name, quantity greater than zero, and buyer type.",
        CountRows(
            Filter(
                colSoldItems,
                BuyerType in ["Farmer group", "Institution", "NGO/project", "Other named buyer"] &&
                IsBlank(BuyerName)
            )
        ) > 0,
        "Buyer name is required for named buyer sales.",
        Blank()
    )
);

If(!IsBlank(varValidationMessage), Notify(varValidationMessage, NotificationType.Error));
```

## 5. Capture GPS Coordinates

Use this on a **Capture GPS** button.

```powerfx
Set(varLatitude, Location.Latitude);
Set(varLongitude, Location.Longitude);

Patch(
    colCurrentReport,
    First(colCurrentReport),
    {
        Latitude: varLatitude,
        Longitude: varLongitude
    }
);
```

## 6. Add Potted Species Row

Use this on an **Add Potted Species** button.

```powerfx
Collect(
    colPottedItems,
    {
        ActivityId: GUID(),
        ReportId: varReportId,
        Species: drpPottedSpecies.Selected.CommonName,
        ActivityType: "Potted",
        Quantity: Value(txtPottedQuantity.Text),
        Unit: "Seedlings",
        Comments: txtPottedComments.Text
    }
);
```

## 7. Add Sold Species Row

Use this on an **Add Sold Species** button.

```powerfx
Collect(
    colSoldItems,
    {
        ActivityId: GUID(),
        ReportId: varReportId,
        Species: drpSoldSpecies.Selected.CommonName,
        ActivityType: "Sold",
        Quantity: Value(txtSoldQuantity.Text),
        Unit: "Seedlings",
        BuyerType: drpBuyerType.Selected.Value,
        BuyerName: If(
            drpBuyerType.Selected.Value = "Individual walk-in",
            Blank(),
            txtBuyerName.Text
        ),
        AmountReceived: If(
            IsBlank(txtAmountReceived.Text),
            Blank(),
            Value(txtAmountReceived.Text)
        ),
        Comments: txtSoldComments.Text
    }
);
```

## 8. Save Draft Offline

Use this on a **Save Draft** button after validation.

```powerfx
RemoveIf(colDraftReports, ReportId = varReportId);
RemoveIf(colDraftActivities, ReportId = varReportId);

Patch(
    colCurrentReport,
    First(colCurrentReport),
    {
        ReportDate: datReportDate.SelectedDate,
        NurseryName: txtNurseryName.Text,
        ActivityType: drpActivityType.Selected.Value,
        Notes: txtNotes.Text,
        SyncStatus: "Draft"
    }
);

Collect(
    colDraftReports,
    First(colCurrentReport)
);

Collect(colDraftActivities, colPottedItems);
Collect(colDraftActivities, colSoldItems);

SaveData(colDraftReports, "seedling_draft_reports");
SaveData(colDraftActivities, "seedling_draft_activities");

Notify("Draft saved on this device.", NotificationType.Success);
```

## 9. Submit with Online/Offline Sync

Use this on the **Submit** button.

```powerfx
If(
    !IsBlank(varValidationMessage),
    Notify(varValidationMessage, NotificationType.Error),
    If(
        Connection.Connected,
        Patch(
            DailyReport,
            Defaults(DailyReport),
            Patch(
                First(colCurrentReport),
                {
                    ReportDate: datReportDate.SelectedDate,
                    NurseryName: txtNurseryName.Text,
                    ActivityType: drpActivityType.Selected.Value,
                    Notes: txtNotes.Text,
                    SyncStatus: "Synced",
                    SubmittedAt: Now()
                }
            )
        );

        ForAll(
            colPottedItems,
            Patch(SeedlingActivity, Defaults(SeedlingActivity), ThisRecord)
        );

        ForAll(
            colSoldItems,
            Patch(SeedlingActivity, Defaults(SeedlingActivity), ThisRecord)
        );

        Notify("Report submitted successfully.", NotificationType.Success),

        Collect(
            colPendingSync,
            {
                Report: Patch(
                    First(colCurrentReport),
                    {
                        ReportDate: datReportDate.SelectedDate,
                        NurseryName: txtNurseryName.Text,
                        ActivityType: drpActivityType.Selected.Value,
                        Notes: txtNotes.Text,
                        SyncStatus: "Pending sync"
                    }
                ),
                Activities: Ungroup(
                    Table(
                        {Items: colPottedItems},
                        {Items: colSoldItems}
                    ),
                    Items
                )
            }
        );
        SaveData(colPendingSync, "seedling_pending_sync");
        Notify("No internet connection. Report saved and will sync later.", NotificationType.Warning)
    )
);
```

## 10. Sync Pending Records

Use this on a **Sync Pending Reports** button or on the app timer when online.

```powerfx
If(
    Connection.Connected,
    ForAll(
        colPendingSync,
        Patch(DailyReport, Defaults(DailyReport), Patch(Report, {SyncStatus: "Synced", SubmittedAt: Now()}));
        ForAll(
            Activities,
            Patch(SeedlingActivity, Defaults(SeedlingActivity), ThisRecord)
        )
    );

    Clear(colPendingSync);
    SaveData(colPendingSync, "seedling_pending_sync");
    Notify("Pending reports synced.", NotificationType.Success),
    Notify("Still offline. Sync will run when internet is available.", NotificationType.Warning)
);
```

## 11. Duplicate Prevention

Use `ReportId` and `ActivityId` as unique values. If the data source supports alternate keys, configure:

- DailyReport alternate key: `ReportId`
- SeedlingActivity alternate key: `ActivityId`

When alternate keys are not available, filter before patching:

```powerfx
If(
    IsBlank(LookUp(DailyReport, ReportId = ThisRecord.Report.ReportId)),
    Patch(DailyReport, Defaults(DailyReport), ThisRecord.Report)
);
```

## 12. Photo Capture

For Dataverse image/file columns or SharePoint attachments, bind an **Add picture** or **Camera** control to the report record. If photos are required only for selected conditions, set the photo card required logic to:

```powerfx
drpActivityType.Selected.Value in ["Sold", "Both"] || tglSupervisorRequiresPhoto.Value
```

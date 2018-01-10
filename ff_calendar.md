# Calendar

## Props

- **calendarOptions**
  - See insitu.Views.Calendar2 for available calendar options.
- **valueType**
  - date/month. Determines whether the selected month/year or the selected date is stored as the field value.
- **format**
  - DD.MM.YYYY
- **multiselectSeparator**
   - ', '
- **deselectTriggersChange**
   - boolean
- **autoClose**
   - boolean
   - default false
- **closeDelay**
   - in Milliseconds
   - default: 750
- **alwaysOpen**
   - default: false
- **clickToClose**
   - default: true,
- **closeAfterSelect**
   - default: true,
- **calendarParentElement**
   - Optional. The element that the calendar (dropout content view) will be append to instead of the dropout content area.
- **selectDateCallback**
- **deselectDateCallback**
- **noDateSelectedCallback**
- **selectMonthCallback**
- **selectYearCallback**
- **valuePlaceholderLabel**
- **willOpenCallback**
- **didRenderDateCallback**
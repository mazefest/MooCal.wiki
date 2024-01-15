## Classic
The classic calendar style gives you a simplistic numbered calendar, with the ability to display events inside of the calendar day view.

<p align="center">
<img src="https://github.com/mazefest/MooCal/blob/master/ReadMeResources/Gif_ClassicCalendar_Scroll.gif" width="200" alt="ClassicNumberedScrollGif">

<img src="https://github.com/mazefest/MooCal/blob/master/ReadMeResources/Gif_ClassicCalendarWithEvents_Scroll.gif" width="200" alt="Gif_ClassicCalendarWithEvents_Scroll">
</p>

IMPORTANT: Anytime you use a `CalendarDayView` other than `.custom(:)` you must pass `EmptyView` as the generic type into the `ScrollableCalendarView`.

```swift
    var body: some View {
        ScrollableCalendarView<EmptyView>( // <-- IMPORTANT!!
            viewModel: viewModel,
            calendarDayView: .classic([/*Data*/]) <-- pass data here
        )
    }
```
To make data display in the correct calendar days, you must make your data conform to `ClassicCalendarData` and then pass an array of all the items into the `calendarDayView` as outline above.

<p align="center">
<img src="https://github.com/mazefest/MooCal/blob/master/ReadMeResources/SS_ClassicCalendarData.png" width="200" alt="SS_ClassicCalendarData">
</p>

## Numbered Implementation

<p align="center">
<img src="https://github.com/mazefest/MooCal/blob/master/ReadMeResources/Gif_ClassicNumbered_Scroll.gif" width="200" alt="ClassicNumberedScrollGif">
</p>

If you want to implement a classic calendar with the day of month number centered, then using the `.numbered(:)` calendarDayView is the way to go. You can customize it further by initializing parameters for the `ClassicNumberedDayViewConfig`, if you want the default representation, just initialize the `ClassicNumberedDayViewConfig` and pass it into the `.numbered(:)` enum.

```swift
var body: some View {
    ScrollableCalendarView<EmptyView>( // <-- IMPORTANT
        viewModel: viewModel,
        calendarDayView: .numbered(ClassicNumberedDayViewConfig())
    )
}

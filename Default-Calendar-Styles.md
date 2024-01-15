## Classic Implementation

<img src="ReadMeResources/ClassicCalendarScroll.gif" width="200" alt="">

IMPORTANT: Anytime you use a `CalendarDayView` other than `.custom(:)` you must pass `EmptyView` as the generic type into the `ScrollableCalendarView`.

If you are wanting a classic calendar implementation, you can pass `.classic(:)` into the calendaryDayView parameter. 

```swift
    var body: some View {
        ScrollableCalendarView<EmptyView>( // <-- IMPORTANT!!
            viewModel: viewModel,
            calendarDayView: .classic([/*Data*/])
        )
    }
```

## Numbered Implementation
If you want to implement a classic calendar with the day of month number centered, then using the `.numbered(:)` calendarDayView is the way to go. You can customize it further by initializing parameters for the `ClassicNumberedDayViewConfig`, if you want the default representation, just initialize the `ClassicNumberedDayViewConfig` and pass it into the `.numbered(:)` enum.

```swift
var body: some View {
    ScrollableCalendarView<EmptyView>( // <-- IMPORTANT
        viewModel: viewModel,
        calendarDayView: .numbered(ClassicNumberedDayViewConfig())
    )
}
```
<img src="https://github.com/mazefest/MooCal/blob/master/ReadMeResources/ClassicNumberedScroll.gif" width="200" alt="ClassicNumberedScrollGif">

This also allows you to pass an array of data into it. The Data must conform to `ClassicCalendarData`, if you do this data in the calendar will show up like so.


<img src="ReadMeResources/Screenshot 2024-01-14 at 1.05.05 PM.png" width="200" alt="">

<img src="ReadMeResources/classicCalScrollWithEvents.gif" width="200" alt="">
# Components

More than 100 components, each tested, keyboard-operable, accessible and drawn from the theme's tokens. Every one is in the [live gallery](https://alexkads.github.io/RavenRS/demo/) and in [`examples/component-gallery`](https://github.com/alexkads/RavenRS/blob/master/examples/component-gallery).

| Group | Components |
|---|---|
| Buttons and commands | `Button`, `IconButton`, `ToggleButton`, `ToggleGroup`, `ButtonGroup`, `SplitButton`, `SegmentedControl`, `Toolbar`, `FloatingToolbar`, `ThemePicker`, `ThemeEditor`, `ThemeSwitcher` |
| Text and choices | `TextField`, `TextArea`, `NumberField`, `MaskedField`, `InputOtp`, `Select`, `Combobox`, `LookupField`, `TagBox`, `Checkbox`, `RadioGroup`, `Toggle`, `Slider`, `ValueSlider`, `InlineRename`, `Stepper`, `Rating`, `ColorPicker`, `FileUpload`, `DropZone`, `ImageField` |
| Forms | `FormField` with validators, `FormLayout`, `FilterBuilder`, `Wizard`, `StepIndicator`, `Label`, `HelpTip` |
| Dates and scheduling | `Calendar`, `DatePicker`, `DateRangePicker`, `TimePicker`, `DateTimePicker`, `YearView`, `EventCalendar`, `Scheduler`, `RecurrenceEditor`, `Timeline` |
| Navigation | `Ribbon`, `Menubar`, `Tabs`, `DocumentTabs`, `Sidebar`, `Breadcrumb`, `Pagination`, `Disclosure`, `Accordion`, `CommandPalette` (⌘K) |
| Overlays | `Dialog`, `ConfirmDialog`, `Sheet`, `FloatingPanel`, `SplashScreen`, `Popover`, `HoverCard`, `Tooltip`, `DropdownMenu`, `ContextMenu`, `Toaster` |
| Data | `DataGrid`, `TreeView`, `CardView`, `Table`, `List`, `VirtualList`, `SortableList`, `FileBrowser`, `Stat`, `Barcode` |
| Charts | `Chart` (line, area, bar, pie, doughnut, radar, radial, scatter, sparkline, candlestick), `ChartCard`, `SankeyChart` |
| Layout | `VStack`, `HStack`, `Grid`, `ZStack`, `ScrollView`, `Splitter`, `SplitPanes`, `DockArea`, `TileLayout`, `Card`, `GlassCard`, `Section`, `PageHeader`, `StatusBar`, `TitleBar`, `responsive` |
| Media and feedback | `Image`, `Icon` (200 Lucide icons), `ImageLightbox`, `CompareView`, `ZoomPanView`, `CurveEditor`, `Histogram`, `Carousel`, `Avatar`, `Badge`, `EmptyState`, `Alert`, `ProgressBar`, `Spinner`, `Skeleton`, `Kbd`, `CodeBlock`, `ReleaseNotes`, `Lottie` |
| Assistants | `Chat`, `RichText`, `AttachmentStrip`, `AudioPlayerButton`, `ModelPicker` |
| Training and support | `Recorder`, `MoviePlayer`, `MovieAssistant`, `MovieChat`, `MovieEditor`, `FlightRecorder`, `BugReporter` |

The full list, with every member of each group, is in the [README](https://github.com/alexkads/RavenRS/blob/master/README.md#components).

## Themes

Three themes come built in: **Raven Dark**, **Raven Light** and **Raven Glass**. Components use semantic roles (`Semantic::Ink`, `Semantic::Accent`, `Semantic::SurfaceElevated`…) so they follow the theme without any code, and text contrast is checked against WCAG AA in the test suite. The tokens are documented in [docs/design-system](https://github.com/alexkads/RavenRS/blob/master/docs/design-system).

## When a component is done

1. It uses the public API only, like every built-in component.
2. Colors, radii and spacing come from the theme, and it looks right in all three themes.
3. It works with the keyboard: focusable, Enter and Space to activate, arrows where they make sense, Escape to close.
4. It has behavior tests driven through `Ui`.
5. It is in the gallery, the README and the site, with an example.
6. Its public type and builder methods have rustdoc.

See [docs/QUALITY.md](https://github.com/alexkads/RavenRS/blob/master/docs/QUALITY.md) for the complete quality bar, and [[Contributing]] to add one.

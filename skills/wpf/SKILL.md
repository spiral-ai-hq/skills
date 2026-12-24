---
name: wpf
description: Builds and modernizes Windows Presentation Foundation (WPF) desktop apps - MVVM with view models, INotifyPropertyChanged and commands (including CommunityToolkit.Mvvm source generators), data bindings and binding error debugging, styles, templates and resource dictionaries, UI thread rules with the Dispatcher and async/await, list virtualization, and per-monitor high-DPI support. Use when the user mentions WPF, XAML, MVVM, ICommand, ObservableCollection, DataTemplate, Dispatcher, a frozen or blurry WPF window, or moving a WPF app to modern .NET.
---

# WPF

Write WPF code that keeps logic out of code-behind, binds cleanly, never blocks the UI thread, and looks sharp on high-DPI screens.

## When to use

- New WPF screens or refactoring code-behind into MVVM.
- Bindings that silently fail, UIs that freeze, slow lists, blurry text on scaled monitors.
- Moving a WPF app from .NET Framework to modern .NET (see also the project-file steps for that port).

## When not to use

- Cross-platform desktop needs: WPF runs on Windows only.

## Before you start

- Target framework (`net48` or `net8.0-windows` or later) and whether the project uses an MVVM library already.
- Visual Studio or Rider version, so you can use the XAML binding diagnostics.
- Any third-party control suites and their supported framework versions.

## Workflow

1. **Project setup on modern .NET:**
   ```xml
   <PropertyGroup>
     <OutputType>WinExe</OutputType>
     <TargetFramework>net8.0-windows</TargetFramework>
     <UseWPF>true</UseWPF>
     <Nullable>enable</Nullable>
   </PropertyGroup>
   ```
2. **View models with CommunityToolkit.Mvvm** (NuGet `CommunityToolkit.Mvvm`):
   ```csharp
   using CommunityToolkit.Mvvm.ComponentModel;
   using CommunityToolkit.Mvvm.Input;

   public partial class OrdersViewModel : ObservableObject
   {
       private readonly IOrderService _service;
       public OrdersViewModel(IOrderService service) => _service = service;

       [ObservableProperty]
       private string _search = "";

       public ObservableCollection<Order> Orders { get; } = new();

       [RelayCommand]
       private async Task LoadAsync()
       {
           var items = await _service.GetOrdersAsync(Search);  // runs off the UI thread inside the service
           Orders.Clear();                                      // back on the UI thread after await
           foreach (var o in items) Orders.Add(o);
       }
   }
   ```
   The class must be `partial`. The generator creates `Search` and `LoadCommand`. Without the toolkit, implement `INotifyPropertyChanged` and `ICommand` by hand.
3. **Bind in XAML:**
   ```xml
   <TextBox Text="{Binding Search, UpdateSourceTrigger=PropertyChanged}" />
   <Button Content="Load" Command="{Binding LoadCommand}" />
   <ListBox ItemsSource="{Binding Orders}"
            VirtualizingPanel.IsVirtualizing="True"
            VirtualizingPanel.VirtualizationMode="Recycling">
     <ListBox.ItemTemplate>
       <DataTemplate>
         <TextBlock Text="{Binding Customer}" />
       </DataTemplate>
     </ListBox.ItemTemplate>
   </ListBox>
   ```
   Set `DataContext` once (from DI or the window constructor). Add `d:DataContext="{d:DesignInstance Type=vm:OrdersViewModel}"` for design-time IntelliSense.
4. **Debug bindings.** Failed bindings do not throw; they log. Read the XAML Binding Failures window in Visual Studio or the Output window. For one binding, add `PresentationTraceSources.TraceLevel=High` (namespace `System.Diagnostics` in XAML) to see each step.
5. **Threading rules.**
   - Only the UI thread may touch UI elements and collections bound to them.
   - Use `async`/`await` for I/O; the code after `await` resumes on the UI thread by default in WPF.
   - CPU-heavy work goes in `Task.Run`, results applied after the await.
   - From a background thread: `Application.Current.Dispatcher.InvokeAsync(() => ...)`.
   - Never call `.Result` or `.Wait()` on a task from the UI thread; it can deadlock.
   - For collections updated from several threads, `BindingOperations.EnableCollectionSynchronization(collection, lockObj)`.
6. **Styles and resources.**
   - Put shared styles in `ResourceDictionary` files merged in `App.xaml`.
   - Use `BasedOn="{StaticResource {x:Type Button}}"` to extend default styles.
   - `StaticResource` resolves once; use `DynamicResource` only for values that change at runtime (theme switching).
   - Use `ControlTemplate` to change how a control looks and `DataTemplate` to show data.
   - Newer .NET versions add built-in Fluent styling; check the WPF "What's new" pages on Microsoft Learn for your version.
7. **High DPI.** Add an application manifest with per-monitor awareness:
   ```xml
   <application xmlns="urn:schemas-microsoft-com:asm.v3">
     <windowsSettings>
       <dpiAwareness xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">PerMonitorV2</dpiAwareness>
     </windowsSettings>
   </application>
   ```
   WPF layout is in device-independent units, so vectors scale. Provide bitmap icons at several sizes or use vector icons. Test by moving the window between monitors at different scale settings.
8. **Test the view models** with plain unit tests; they should not need a window.

## Checks / Common mistakes

- Logic in code-behind event handlers that cannot be tested: move to commands.
- Replacing an `ObservableCollection` instance without raising a property change: the UI keeps the old one.
- Turning off virtualization by putting a list inside a `ScrollViewer` or `StackPanel` that gives it infinite height.
- Memory leaks from event subscriptions to long-lived objects; unsubscribe or use weak events.
- `async void` methods outside event handlers: exceptions crash the app.
- Blurry text after a transform: try `UseLayoutRounding="True"` and `TextOptions.TextFormattingMode="Display"` for small text.

## Output

The XAML and C# changes, how they were verified (build, unit tests, a manual run on a scaled monitor), and any binding warnings left in the Output window.

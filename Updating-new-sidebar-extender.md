In platform `1.0.3`, a big change was implemented, the way the sidebars are handled. [Laravel-sidebar](https://github.com/Maatwebsite/Laravel-Sidebar) has been tagged `2.0`, the version introducing these new improvements.

Please read the [Upgrade Guide](https://github.com/Maatwebsite/Laravel-Sidebar/wiki/Upgrade-guide) carefully.

There is no more need for a `SidebarViewComposer`, instead create a `Sidebar/SidebarExtender.php` file, copy over the contents of your old `SidebarViewComposer@compose` to `extendWith` method on the `SidebarExtender` class.

Change the following type hints:

- `SidebarGroup` => `Maatwebsite\Sidebar\Group`
- `SidebarItem` => `Maatwebsite\Sidebar\Item`

In `app/Http/Kernel.php` add the following middleware `'Maatwebsite\Sidebar\Middleware\ResolveSidebars',` after `ShareErrorsFromSession`, in the protected `$middleware` property.


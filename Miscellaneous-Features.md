# Miscellaneous Features
IDC Core features many smaller features that don't need their own wiki pages.

## Trader Talk Icons
Trader talk icons are the yellow icons that appear when you get close to a trader. Sometimes those icons can be annoying. IDC Core allows those icons to be disabled. The property `NoTraderIcons` will fully disable the trader talk icons. The property `NoTraderIconsNight` will prevent those icons from appearing if the trader is currently closed. Only one option can be enabled at a time.
```xml
<property class="TraderIconsConfig">
  <property name="NoTraderIcons" value="false"/>
  <property name="NoTraderIconsNight" value="true"/>
</property>
```
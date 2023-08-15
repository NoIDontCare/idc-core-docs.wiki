# Miscellaneous Features
IDC Core features many smaller features that don't need their own wiki pages. All features can be configured in the config file `IDCCore\config\blocks.xml`.

## Trader Talk Icons
Trader talk icons are the yellow icons that appear when you get close to a trader. Sometimes those icons can be annoying. IDC Core allows those icons to be disabled. The property `NoTraderIcons` will fully disable the trader talk icons. The property `NoTraderIconsNight` will prevent those icons from appearing if the trader is currently closed. Only one option can be enabled at a time.
```xml
<property class="TraderIconsConfig">
  <property name="NoTraderIcons" value="false"/>
  <property name="NoTraderIconsNight" value="true"/>
</property>
```

## No Zombie Spawns in Landclaims
By default, landclaims don't prevent zombies from spawning inside them. IDC Core has the ability to fix that. With this feature enabled, zombies cannot spawn inside landclaims for any reason. This feature is enabled by default however if you'd like to turn it off, the following property should be changed.
```xml
<property name="PreventZombiesInLandclaims" value="true"/>
```
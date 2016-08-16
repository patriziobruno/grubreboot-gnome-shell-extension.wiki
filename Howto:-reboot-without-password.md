Welcome to the grubreboot-gnome-shell-extension wiki!

Save this:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE policyconfig PUBLIC
 "-//freedesktop//DTD PolicyKit Policy Configuration 1.0//EN"
 "http://www.freedesktop.org/standards/PolicyKit/1.0/policyconfig.dtd">
<policyconfig>

  

  <vendor>GRUB Boot Manager</vendor>
  <vendor_url>http://grub.org/</vendor_url>
  <icon_name>grub</icon_name>


  <action id="org.grub.reboot">
    
    <description>Reboot the system to a specified entry</description>
    <message>Authentication is required to reboot the system.</message>
    <defaults>
      <allow_any>auth_admin</allow_any>
      <allow_inactive>auth_admin</allow_inactive>
      <allow_active>yes</allow_active>
    </defaults>
    <annotate key="org.freedesktop.policykit.exec.path">/usr/sbin/grub-reboot</annotate>
  </action>
```
</policyconfig>

as ```/usr/share/polkit-1/actions/org.grub.reboot.policy```
# Fluent rEFInd Theme

A minimal, modern rEFInd bootloader theme inspired by Microsoft's Fluent Design language, featuring both **Dark** and **Light** modes.


## Preview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/9ca958d8-5d15-4efe-85fb-2d215c2cced1" alt="Fluent Dark Mode" width="100%" /><br />
      <b>Dark Mode</b>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/2addce75-fee4-458e-8618-985000d91b01" alt="Fluent Light Mode" width="100%" /><br />
      <b>Light Mode</b>
    </td>
  </tr>
</table>

## Features
* **Dual Themes:** Includes both **Dark** and **Light** modes with clean gradient backgrounds and high-contrast OS/tool icons.
* **Fluent Design Style:** Crisp flat-layered iconography for a modern boot menu experience.
* **High Resolution:** Optimized for standard Full HD (`1920x1080`) and `1920x1200` displays.

## Installation
1. Clone or download this repository.
2. Copy the `themes` folder directly into your EFI partition at `EFI/refind/` (merge/replace if prompted).
3. Open `EFI/refind/refind.conf` and add the following line at the bottom:
   ```text
   include themes/theme.conf

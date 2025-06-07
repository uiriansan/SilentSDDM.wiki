# Options

```js
[Group]
option1 = value
option2 = value
```

<table>
    <tbody>
        <tr>
            <td>Group</td>
            <td>Option</td>
            <td>Type</td>
            <td>Range</td>
            <td>Default value</td>
        </tr>
        <tr>
            <td rowspan="9">[General]</td>
            <td>font</td>
            <td>string</td>
            <td>&nbsp;</td>
            <td>"RedHatDisplay"</td>
        </tr>
        <tr>
            <td>text_color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>active_text_color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>background_color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>background_opacity</td>
            <td>real</td>
            <td>0.0 ≤ ⁠R ≤ 1.0</td>
            <td>0.15</td>
        </tr>
        <tr>
            <td>active_background_color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>active_background_opacity</td>
            <td>real</td>
            <td>0.0 ≤ ⁠R ≤ 1.0</td>
            <td>0.30</td>
        </tr>
        <tr>
            <td>enable_animations</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>true</td>
        </tr>
        <tr>
            <td>blur_radius</td>
            <td>int</td>
            <td>0 ≤ i ≤ 100</td>
            <td>32</td>
        </tr>
        <tr>
            <td rowspan="4">[LockScreen]</td>
            <td>display</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>true</td>
        </tr>
        <tr>
            <td>background</td>
            <td>string</td>
            <td>&nbsp;</td>
            <td>"backgrounds/default.jpg"</td>
        </tr>
        <tr>
            <td>blur</td>
            <td>real</td>
            <td>0.0 ≤ ⁠R ≤ 1.0</td>
            <td>1.0</td>
        </tr>
        <tr>
            <td>center_clock_and_date</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>false</td>
        </tr>
        <tr>
            <td rowspan="5">[LockScreen.Clock]</td>
            <td>display</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>true</td>
        </tr>
        <tr>
            <td>format</td>
            <td>string</td>
            <td>&nbsp;</td>
            <td>"hh:mm"</td>
        </tr>
        <tr>
            <td>font_size</td>
            <td>int</td>
            <td>1 ≤ i ≤ N</td>
            <td>60</td>
        </tr>
        <tr>
            <td>color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>margin_top</td>
            <td>int</td>
            <td>0 ≤ i ≤ N</td>
            <td>####################</td>
        </tr>
        <tr>
            <td rowspan="5">[LockScreen.Date]</td>
            <td>display</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>true</td>
        </tr>
        <tr>
            <td>format</td>
            <td>string</td>
            <td>&nbsp;</td>
            <td>"dddd, MMMM dd, yyyy"</td>
        </tr>
        <tr>
            <td>font_size</td>
            <td>int</td>
            <td>1 ≤ i ≤ N</td>
            <td>12</td>
        </tr>
        <tr>
            <td>color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>margin_top</td>
            <td>int</td>
            <td>0 ≤ i ≤ N</td>
            <td>####################</td>
        </tr>
        <tr>
            <td rowspan="5">[LockScreen.PressAnyKey]</td>
            <td>display</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>true</td>
        </tr>
        <tr>
            <td>font_size</td>
            <td>int</td>
            <td>0 ≤ i ≤ N</td>
            <td>9</td>
        </tr>
        <tr>
            <td>icon_size</td>
            <td>int</td>
            <td>0 ≤ i ≤ N</td>
            <td>18</td>
        </tr>
        <tr>
            <td>color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>margin_bottom</td>
            <td>int</td>
            <td>0 ≤ i ≤ N</td>
            <td>####################</td>
        </tr>
        <tr>
            <td rowspan="2">[LoginScreen]</td>
            <td>background</td>
            <td>string</td>
            <td>&nbsp;</td>
            <td>"backgrounds/default.jpg"</td>
        </tr>
        <tr>
            <td>blur</td>
            <td>real</td>
            <td>0.0 ≤ ⁠R ≤ 1.0</td>
            <td>0.0</td>
        </tr>
        <tr>
            <td rowspan="2">[LoginScreen.LoginArea]</td>
            <td>certer_vertically</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>true</td>
        </tr>
        <tr>
            <td>margin_top</td>
            <td>int</td>
            <td>0 ≤ i ≤ N</td>
            <td>####################</td>
        </tr>
        <tr>
            <td rowspan="8">[LoginScreen.LoginArea.Avatar]</td>
            <td>active_size</td>
            <td>int</td>
            <td>1 ≤ i ≤ N</td>
            <td>120</td>
        </tr>
        <tr>
            <td>inactive_size</td>
            <td>int</td>
            <td>1 ≤ i ≤ N</td>
            <td>80</td>
        </tr>
        <tr>
            <td>inactive_opacity</td>
            <td>real</td>
            <td>0.0 ≤ ⁠R ≤ 1.0</td>
            <td>0.5</td>
        </tr>
        <tr>
            <td>shape</td>
            <td>string</td>
            <td>"circle" or<br/>"square" or<br/>"squircle"</td>
            <td>"circle"</td>
        </tr>
        <tr>
            <td>border</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>false</td>
        </tr>
        <tr>
            <td>border_color</td>
            <td>color</td>
            <td>&nbsp;</td>
            <td>#FFFFFF</td>
        </tr>
        <tr>
            <td>border_size</td>
            <td>int</td>
            <td>1 ≤ i ≤ 10</td>
            <td>2</td>
        </tr>
        <tr>
            <td>shadow</td>
            <td>bool</td>
            <td>&nbsp;</td>
            <td>true</td>
        </tr>
    </tbody>
</table>

### LoginScreen > LoginArea > Avatar > shape
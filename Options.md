<table><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="2" align="right">
                    <a href="#category-general">[General]</a>
                </td>
                <td align="left">
                    <a href="#enableAnimations">enable-animations</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#animatedBackgroundPlaceholder">animated-background-placeholder</a>
                </td>
                <td align="center">string</td>
                <td align="center"></td>
                <td align="center">File in `backgrounds/`</td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="10" align="right">
                    <a href="#category-lockscreen">[LockScreen]</a>
                </td>
                <td align="left">
                    <a href="#lockScreenDisplay">display</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenPaddingTop">padding-top</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenPaddingRight">padding-right</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenPaddingBottom">padding-bottom</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenPaddingLeft">padding-left</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenBackground">background</a>
                </td>
                <td align="center">string</td>
                <td align="center">default.jpg</td>
                <td align="center">File in `backgrounds/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenUseBackgroundColor">use-background-color</a>
                </td>
                <td align="center">bool</td>
                <td align="center">false</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#000000</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenBlur">blur</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockScreenBrightness">brightness</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="8" align="right">
                    <a href="#category-lockscreen-clock">[LockScreen.Clock]</a>
                </td>
                <td align="left">
                    <a href="#clockDisplay">display</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#clockPosition">position</a>
                </td>
                <td align="center">string</td>
                <td align="center">top-center</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#clockAlign">align</a>
                </td>
                <td align="center">string</td>
                <td align="center">center</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#clockFormat">format</a>
                </td>
                <td align="center">string</td>
                <td align="center">hh:mm</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qtime.html#toString">QTime format string</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#clockFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#clockFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">70</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#clockFontWeight">font-weight</a>
                </td>
                <td align="center">int</td>
                <td align="center">900</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#clockColor">color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="7" align="right">
                    <a href="#category-lockscreen-date">[LockScreen.Date]</a>
                </td>
                <td align="left">
                    <a href="#dateDisplay">display</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#dateFormat">format</a>
                </td>
                <td align="center">string</td>
                <td align="center">dddd, MMMM dd, yyyy</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qdate.html#toString">QDate format string</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#dateFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#dateFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">14</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#dateFontWeight">font-weight</a>
                </td>
                <td align="center">int</td>
                <td align="center">400</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#dateColor">color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#dateMarginTop">margin-top</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="11" align="right">
                    <a href="#category-lockscreen-message">[LockScreen.Message]</a>
                </td>
                <td align="left">
                    <a href="#lockMessageDisplay">display</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessagePosition">position</a>
                </td>
                <td align="center">string</td>
                <td align="center">bottom-center</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageAlign">align</a>
                </td>
                <td align="center">string</td>
                <td align="center">center</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageText">text</a>
                </td>
                <td align="center">string</td>
                <td align="center">Press any key</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">12</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageFontWeight">font-weight</a>
                </td>
                <td align="center">int</td>
                <td align="center">400</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageIcon">icon</a>
                </td>
                <td align="center">string</td>
                <td align="center">enter.svg</td>
                <td align="center">File in `icons/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageColor">color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#lockMessageSpacing">spacing</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="9" align="right">
                    <a href="#category-loginscreen">[LoginScreen]</a>
                </td>
                <td align="left">
                    <a href="#loginScreenPaddingTop">padding-top</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenPaddingRight">padding-right</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenPaddingBottom">padding-bottom</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenPaddingLeft">padding-left</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenBackground">background</a>
                </td>
                <td align="center">string</td>
                <td align="center">default.jpg</td>
                <td align="center">File in `backgrounds/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenUseBackgroundColor">use-background-color</a>
                </td>
                <td align="center">bool</td>
                <td align="center">false</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#000000</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenBlur">blur</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginScreenBrightness">brightness</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="2" align="right">
                    <a href="#category-loginscreen-loginarea">[LoginScreen.LoginArea]</a>
                </td>
                <td align="left">
                    <a href="#loginAreaPosition">position</a>
                </td>
                <td align="center">string</td>
                <td align="center">center</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginAreaAlign">align</a>
                </td>
                <td align="center">string</td>
                <td align="center">center</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="9" align="right">
                    <a href="#category-loginscreen-loginarea-avatar">[LoginScreen.LoginArea.Avatar]</a>
                </td>
                <td align="left">
                    <a href="#avatarShape">shape</a>
                </td>
                <td align="center">string</td>
                <td align="center">circle</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarBorderRadius">border-radius</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarActiveSize">active-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">120</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarInactiveSize">inactive-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">80</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarInactiveOpacity">inactive-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.35</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarActiveBorderSize">active-border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarInactiveBorderSize">inactive-border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarActiveBorderColor">active-border-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#avatarInactiveBorderColor">inactive-border-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="5" align="right">
                    <a href="#category-loginscreen-loginarea-username">[LoginScreen.LoginArea.Username]</a>
                </td>
                <td align="left">
                    <a href="#usernameFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#usernameFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#usernameFontWeight">font-weight</a>
                </td>
                <td align="center">int</td>
                <td align="center">900</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#usernameColor">color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#usernameMarginTop">margin-top</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="15" align="right">
                    <a href="#category-loginscreen-loginarea-passwordinput">[LoginScreen.LoginArea.PasswordInput]</a>
                </td>
                <td align="left">
                    <a href="#passwordInputWidth">width</a>
                </td>
                <td align="center">int</td>
                <td align="center">200</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputHeight">height</a>
                </td>
                <td align="center">int</td>
                <td align="center">30</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputDisplayIcon">display-icon</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">12</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputIcon">icon</a>
                </td>
                <td align="center">string</td>
                <td align="center">password.svg</td>
                <td align="center">File in `icons/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputBorderSize">border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputBorderColor">border-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputBorderRadiusLeft">border-radius-left</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputBorderRadiusRight">border-radius-right</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#passwordInputMarginTop">margin-top</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="18" align="right">
                    <a href="#category-loginscreen-loginarea-loginbutton">[LoginScreen.LoginArea.LoginButton]</a>
                </td>
                <td align="left">
                    <a href="#loginButtonBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonActiveBackgroundColor">active-background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonActiveBackgroundOpacity">active-background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonIcon">icon</a>
                </td>
                <td align="center">string</td>
                <td align="center">arrow-right.svg</td>
                <td align="center">File in `icons/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">18</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonActiveContentColor">active-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonBorderSize">border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonBorderColor">border-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonBorderRadiusLeft">border-radius-left</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonBorderRadiusRight">border-radius-right</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonMarginLeft">margin-left</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonShowTextIfNoPassword">show-text-if-no-password</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonHideIfNotNeeded">hide-if-not-needed</a>
                </td>
                <td align="center">bool</td>
                <td align="center">false</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">12</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#loginButtonFontWeight">font-weight</a>
                </td>
                <td align="center">int</td>
                <td align="center">600</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="3" align="right">
                    <a href="#category-loginscreen-loginarea-spinner">[LoginScreen.LoginArea.Spinner]</a>
                </td>
                <td align="left">
                    <a href="#spinnerSize">size</a>
                </td>
                <td align="center">int</td>
                <td align="center">32</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#spinnerColor">color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#spinnerIcon">icon</a>
                </td>
                <td align="center">string</td>
                <td align="center">spinner.svg</td>
                <td align="center">File in `icons/`</td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="7" align="right">
                    <a href="#category-loginscreen-loginarea-warningmessage">[LoginScreen.LoginArea.WarningMessage]</a>
                </td>
                <td align="left">
                    <a href="#warningMessageFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#warningMessageFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">11</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#warningMessageFontWeight">font-weight</a>
                </td>
                <td align="center">int</td>
                <td align="center">400</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#warningMessageNormalColor">normal-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#warningMessageWarningColor">warning-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#warningMessageErrorColor">error-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#warningMessageMarginTop">margin-top</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="4" align="right">
                    <a href="#category-loginscreen-menuarea-buttons">[LoginScreen.MenuArea.Buttons]</a>
                </td>
                <td align="left">
                    <a href="#menuAreaButtonsSize">size</a>
                </td>
                <td align="center">int</td>
                <td align="center">30</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaButtonsBorderRadius">border-radius</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaButtonsSpacing">spacing</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaButtonsFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="14" align="right">
                    <a href="#category-loginscreen-menuarea-popups">[LoginScreen.MenuArea.Popups]</a>
                </td>
                <td align="left">
                    <a href="#menuAreaPopupsMaxHeight">max-height</a>
                </td>
                <td align="center">int</td>
                <td align="center">300</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsItemHeight">item-height</a>
                </td>
                <td align="center">int</td>
                <td align="center">35</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsSpacing">item-spacing</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsPadding">padding</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsMargin">margin</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsActiveOptionBackgroundColor">active-option-background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsActiveOptionBackgroundOpacity">active-option-background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsActiveContentColor">active-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">11</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#menuAreaPopupsIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="11" align="right">
                    <a href="#category-loginscreen-menuarea-session">[LoginScreen.MenuArea.Session]</a>
                </td>
                <td align="left">
                    <a href="#sessionPopupDirection">popup-direction</a>
                </td>
                <td align="center">string</td>
                <td align="center">up</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionDisplaySessionName">display-session-name</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionMaxWidth">max-width</a>
                </td>
                <td align="center">int</td>
                <td align="center">200</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionActiveBackgroundOpacity">active-background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionActiveContentColor">active-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionBorderSize">border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">10</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#sessionIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="12" align="right">
                    <a href="#category-loginscreen-menuarea-layout">[LoginScreen.MenuArea.Layout]</a>
                </td>
                <td align="left">
                    <a href="#layoutPopupDirection">popup-direction</a>
                </td>
                <td align="center">string</td>
                <td align="center">up</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutPopupWidth">popup-width</a>
                </td>
                <td align="center">int</td>
                <td align="center">180</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutDisplayLayoutName">display-layout-name</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutActiveBackgroundOpacity">active-background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutActiveContentColor">active-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutBorderSize">border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">10</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutIcon">icon</a>
                </td>
                <td align="center">string</td>
                <td align="center">language.svg</td>
                <td align="center">File in `icons/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#layoutIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="8" align="right">
                    <a href="#category-loginscreen-menuarea-keyboard">[LoginScreen.MenuArea.Keyboard]</a>
                </td>
                <td align="left">
                    <a href="#keyboardBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#keyboardBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#keyboardActiveBackgroundOpacity">active-background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#keyboardContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#keyboardActiveContentColor">active-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#keyboardBorderSize">border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#keyboardIcon">icon</a>
                </td>
                <td align="center">string</td>
                <td align="center">keyboard.svg</td>
                <td align="center">File in `icons/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#keyboardIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="10" align="right">
                    <a href="#category-loginscreen-menuarea-power">[LoginScreen.MenuArea.Power]</a>
                </td>
                <td align="left">
                    <a href="#powerPopupDirection">popup-direction</a>
                </td>
                <td align="center">string</td>
                <td align="center">up</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerPopupWidth">popup-width</a>
                </td>
                <td align="center">int</td>
                <td align="center">100</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerActiveBackgroundOpacity">active-background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerActiveContentColor">active-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerBorderSize">border-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#powerIcon">icon</a>
                </td>
                <td align="center">string</td>
                <td align="center">power.svg</td>
                <td align="center">File in `icons/`</td>
            </tr><tr>
                <td align="left">
                    <a href="#powerIconSize">icon-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">16</td>
                <td align="center"></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="14" align="right">
                    <a href="#category-loginscreen-virtualkeyboard">[LoginScreen.VirtualKeyboard]</a>
                </td>
                <td align="left">
                    <a href="#virtualKeyboardScale">scale</a>
                </td>
                <td align="center">int</td>
                <td align="center">1.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardPosition">position</a>
                </td>
                <td align="center">string</td>
                <td align="center">bottom</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardStartHidden">start-hidden</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardKeyContentColor">key-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardKeyColor">key-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardKeyOpacity">key-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardKeyActiveBackgroundColor">key-active-background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardKeyActiveOpacity">key-active-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardSelectionBackgroundColor">selection-background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#CCCCCC</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardSelectionContentColor">selection-content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardPrimaryColor">primary-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#000000</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#virtualKeyboardAccentColor">accent-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#000000</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr><td colspan="5">&nbsp;</td></tr><tr><th align="right">Category</th><th align="left">Option</th><th>Type</th><th>Default value</th><th>Possible values</th></tr><tr><td rowspan="9" align="right">
                    <a href="#category-tooltips">[Tooltips]</a>
                </td>
                <td align="left">
                    <a href="#tooltipsEnable">enable</a>
                </td>
                <td align="center">bool</td>
                <td align="center">true</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsFontFamily">font-family</a>
                </td>
                <td align="center">string</td>
                <td align="center">RedHatDisplay</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsFontSize">font-size</a>
                </td>
                <td align="center">int</td>
                <td align="center">11</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsContentColor">content-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsBackgroundColor">background-color</a>
                </td>
                <td align="center">color</td>
                <td align="center">#FFFFFF</td>
                <td align="center"><a href="https://doc.qt.io/qt-6/qml-color.html#details">QColor</a></td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsBackgroundOpacity">background-opacity</a>
                </td>
                <td align="center">real</td>
                <td align="center">0.0</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsBorderRadius">border-radius</a>
                </td>
                <td align="center">int</td>
                <td align="center">5</td>
                <td align="center"></td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsDisableUser">disable-user</a>
                </td>
                <td align="center">bool</td>
                <td align="center">false</td>
                <td align="center">'true' | 'false'</td>
            </tr><tr>
                <td align="left">
                    <a href="#tooltipsDisableLoginButton">disable-login-button</a>
                </td>
                <td align="center">bool</td>
                <td align="center">false</td>
                <td align="center">'true' | 'false'</td>
            </tr></table>
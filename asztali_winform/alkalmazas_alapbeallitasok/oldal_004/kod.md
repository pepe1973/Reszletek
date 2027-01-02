### Űrlap vezérlőelemek elhelyezése

Alakítsuk ki a következő elrendezést:

![kep_009.png](../kepek/kep_009.png) <br />

- Form:
    - Name: LegoForm
    - Text: Lego Figurák Űrlapja
- Label
    - Name: Label1
    - Text: 5.Feladat:
- ListView
    - Name: LegokLv
- Label
    - Name: Label2
    - Text: 6.Feladat:
- ComboBox
    - Name: TematikaCbox
- Label
    - Name: TematikaLabel
    - Text: Tematikához tartozó címek
    - Visible: False
- TextBox
    - Name: TematikaTbox
    - ScrollBars: Vertical
    - Multiline: True
    - Visible: False
- Label
    - Name: Label7
    - Text: 7.Feladat:
- NumericUpDown
    - Name: MinNUD
    - DecimalPlaces: 1
    - Increment: 1
    - Maximum: 6
    - Minimum: 4
- NumericUpDown
    - Name: MaxNUD
    - DecimalPlaces: 1
    - Increment: 1
    - Maximum: 6
    - Minimum: 4
- Button
    - Name: MagassagBtn
    - Text: Magasság leszűr
- TextBox
    - Name: MagassagTbox
    - ScrollBars: Vertical
    - Multiline: True

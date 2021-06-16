cfg.MUI, cfg.Light


function OnStart()
{
    color = MUI.colors.teal
    app.InitializeUIKit(color.teal)

    lay = MUI.CreateLayout("Linear", "FillXY,VCenter")

        var list = "Apps, Games, Movies, Books"
        rad = MUI.CreateRadioMaterial(list)
        lay.AddChild(rad)

    app.AddLayout(lay)
}
```html
<fieldset class="form-horizontal">
    <legend>Text</legend>
    
    <div class="form-group">
        <label class="col-sm-2 control-label" for="value-1">Überschrift</label>
        <div class="col-sm-10">
            <input class="form-control" id="value-1" type="text" name="REX_INPUT_VALUE[1]" value="REX_VALUE[1]" />
            <p class="help-block">Hier bitte die Überschrift eintragen</p>
        </div>
    </div>
    
    <div class="form-group">
        <label class="col-sm-2 control-label" for="value-2">Intro</label>
        <div class="col-sm-10">
            <textarea class="form-control" id="value-2" name="REX_INPUT_VALUE[2]" rows="10">REX_VALUE[2]</textarea>
            <p class="help-block">Das Intro wird größer als der Fließtext dargestellt.</p>
        </div>
    </div>

</fieldset>

<fieldset class="form-horizontal">
    <legend>Medien</legend>
    
    <div class="form-group">
        <label class="col-sm-2 control-label">Bild</label>
        <div class="col-sm-10">
            REX_MEDIA[id="1" widget="1"]
        </div>
    </div>
</fieldset>
```
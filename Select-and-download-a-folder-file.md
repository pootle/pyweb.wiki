This explains how to display the files in a folder the user may want to download.

## additional imports from flask
`render_template` - this uses the standard template rendering in Flask, so add this if not already present

`send_from_directory` - and this if you want to allow the user to download the selected file.

## other imports
`import pathlib`

## code to display the files, and to download a file

    maskfolder=pathlib.Path('/home/pi/camfiles/masks')
                    # setup a Path to the route folder
                    # in this example a folder with previously created masks

    @camapp.route('/masks')
    def masks():    # show a simple page with a list of files
        files = [str(afile) for afile in  maskfolder.iterdir() if afile.is_file() and afile.suffix == '.png']
                    # select only entries in the folder that are files of type 'png'
                    # (adapt as necessary)
        return render_template('files.html',files=files, header="available mask files", basep='maskfile')
                    # and render this using the template 'files'html' 

    @camapp.route('/maskfile/<filename>')
    def maskfile(filename): # sends the file (after checking it exists..)
        target=maskfolder/filename
        if not target.is_file():
            abort(404, "I'm sorry Dave, I couldn't find that file")
        else:
            return send_from_directory(directory= str(maskfolder), filename= filename, as_attachment=True)


This is the basic code to put up a new web page that lists the files, with each file a link to download that file. 

## linking to the new page
Add this html to create a link that opens the mask in a new browser tab.

`<a href="masks" target="_blank" class="btnlike" >select mask file</a>`

The user can select the file to download and close the tab to return to the previous page

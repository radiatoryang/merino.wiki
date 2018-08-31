all releases and downloads are at https://github.com/radiatoryang/merino/releases

v0.3.4.1, 31 August 2018
- unexpanded node children weren't getting exported, and hierarchy / parenting isn't saved yet anyway... for now, at least the order of your nodes will be preserved (see https://github.com/radiatoryang/merino/issues/3) 

v0.3.4, 31 August 2018
- syntax colors now editable in Editor Preferences > Merino (Yarn)
- resizable sidebar (+ remembered and saved via EditorPrefs)
- various settings now remembered between sessions (saved via EditorPrefs)
- line numbers (my solution is brilliant and terrible)
- support for long nodes (250+ lines?)
- fixes for issues #4 (TreeData is null after playmode) and #5 (removed unreliable double-click in Project tab support)

v0.3.3, 28 August 2018
- moved everything into an /Editor/ folder, so now you can actually make builds again!
- new files now use the template at Assets/Merino/Editor/Resources/NewFileTemplate.yarn.txt -- you can save over this or edit it
- refactored and reorganized a bit

v0.3.2, 27 August 2018
- initial release
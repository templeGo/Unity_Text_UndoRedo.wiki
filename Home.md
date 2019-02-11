# UnityのInputFieldでUndoRedoを実装

***

### 基本となるscript
Asset>Script>UIController.cs

InputFieldのtextの変更を反映する

Asset>Script>InputManager.cs

Inputを判別する

Asset>Script>Command.cs

Stackに格納するクラス

Asset>Script>StackController.cs

stackに格納する場所
### コマンドパターンを採用
テキストを更新する処理を保存していく

例:
``` C#
new Command(() => { m_InputField.text = oldText; }, () => { m_InputField.text = lastText; });
 ```

***

### 使い方
LeftControl + ZでUndo

LeftControl + LeftShift + ZでRedo　

SpaceとReturnとBackSpaceで記録される　
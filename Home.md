# UnityのInputFieldでUndoRedoを実装
### コマンドパターンを採用
テキストを更新する処理を保存していく

例:
``` C#
new Command(() => { m_InputField.text = oldText; }, () => { m_InputField.text = lastText; });
 ```

### 使い方
LeftControl + ZでUndo

LeftControl + LeftShift + ZでRedo　

SpaceとReturnとBackSpaceで記録される　
Welcome to the keep2shareSDK wiki!

# Example:
```vb.net
Dim tkn = Await keep2shareSDK.GetToken.Get_Token(TextBox2.Text, TextBox1.Text)
Dim client As keep2shareSDK.IClient = New keep2shareSDK.KClient("xxxxxxx")
Dim rslt = Await client.AccountInfo
Dim rslt = Await client.ListFiles(foldrID, FleORdir, 10, 0, New keep2shareSDK.KClient.RootListOptions.SortOptions With {.name = keep2shareSDK.KClient.SoRt.ascending}, False)
```
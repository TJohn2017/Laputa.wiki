# [SSHTerminalView.swift](https://github.com/StanfordCS194/Team6/blob/main/Laputa/Laputa/View/Terminal/SSHTerminalView.swift)
Main functions used:

## channel(_ channel: NMSSHChannel, didReadData message: String)
This function prints out all the information onto the terminal including, user input, prompts, command outputs, and bytes to show vim window. didReadData message is the bytes that the SSH connection received. We receive all the bytes that are printed onto the terminal. 

## sizeChanged(source: TerminalView, newCols: Int, newRows: Int)
Part of TerminalViewDelegate protocol. Called every time we change the size of the terminal view in SSHTerminalViewController.swift. Tell the underlying terminal view in SwiftTerm the newly resized dimensions.

## send(source: TerminalView, data: ArraySlice<UInt8>)
Part of TerminalViewDelegate protocol. Sends the data written into the pseudo terminal to the SSH connection channel.

## isConnected()
Checks if the current SSH session is connected.
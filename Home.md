# Some useful snippets for Xcode

## 1. Preview with SwiftUI (for Xcode 11 or later)

    import SwiftUI

    struct <# Controller name #>Provider : PreviewProvider {
        static var previews: some View {
           ContainerView().edgesIgnoringSafeArea(.all)
    }
    
    struct ContainerView: UIViewControllerRepresentable {
        
        let viewController = <# Controller name #>()
        
        func makeUIViewController(context: Context) -> UIViewController {
            return viewController
        }
        
        func updateUIViewController(_ uiViewController: UIViewController, context: Context) {
            
        }
    }
}

To use run in terminal 
open ~/Library/Developer/Xcode/UserData/CodeSnippets
copy files from Snippets folder
reopen Xcode
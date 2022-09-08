
So, how to setup?
There're two ways to show alert. Let's look into them one by one.



> **Don't forget to import `AlertState`!**
## AlertType

First of all, you can make an `enum` containing some alerts you use in your project.
``` Swift
enum SystemAlert {
    typealias Action = () -> Void
    
    case warning
    case errorHappend(error: Error, dismissAction: Action)
    case retry(primaryAction: Action, secondaryAction: Action)
}
```

To turn each of them into suitable form for SwiftUI's `alert` method, we should make them conform to the protocol `AlertType`. For example, 

``` Swift
extension SystemAlert: AlertType {
    var title: String {
        switch self {
        case .warning:
            return "Warning!"
        case .errorHappend:
            return "Serious error"
        case .retry:
            return "Retry?"
        }
    }
    
    var message: String? {
        switch self {
        case .warning:
            return "A minor error has happend!"
        case .errorHappend(let error, _):
            return error.localizedDescription
        case .retry:
            return nil
        }
    }
    
    var alertButtons: [AlertButton] {
        switch self {
        case .warning:
            return []
        case .errorHappend(_, let dismissAction):
            return [
                AlertButton("OK", action: dismissAction)
            ]
        case .retry(let primaryAction, let secondaryAction):
            return [
                AlertButton("Close", role: .cancel, action: primaryAction),
                AlertButton("retry", action: secondaryAction)
            ]
        }
    }
}
```
The `AlertButton` works as a bridge between you and `alert`'s button of SwiftUI. You should pass an empty array if you don't want to show any buttons but a default 'OK' button.

### Adopt Identifiable
You should adopt `Identifiable` to use package's `showAlert` method. 
``` Swift
extension SystemAlert: Identifiable {
    var id: String {
        return title
    }
}
```
How to make it `Identifiable` depends on you. 


Now you're all ready to use `SystemAlert` in your views.
``` Swift
import SwiftUI
import AlertState

struct ContentView: View {
//   @State var alertState: SystemAlert?
//   or...
     @AlertState<SystemAlert> var alertState

    var body: some View {
        VStack(spacing: 30) {
            Button(action: {
                alertState = .warning
            }) {
                Text("Warning")
            }

            Button(action: {
                alertState = .errorHappend(/* SomeError */, dismissAction: { /* some dismiss action */ })
            }) {
                Text("Error")
            }

            Button(action: {
                alertState = .retry(primaryAction: { /* some actions */ }, secondaryAction: { /* some actions */ })
            }) {
                Text("Retry")
            }
        }
        .showAlert(with: $alertState)
    }
}
```
One thing you should keep in mind is you have to set your `SystemAlert` type value **optional**. Or you can just use `@AlertState` property wrapper which is offered by package and also highly recommended way. 


## MultiButtonAlertType (iOS 15~)

From iOS 15, SwiftUI supports an `alert` capable of keeping more than 2 buttons. If you want to use this feature, just replace `AlertType` to `MultiButtonAlertType` and pass buttons as many as you want.
``` Swift
extension SystemAlert: MultiButtonAlertType {    
    // ...

    var alertButtons: [AlertButton] {
        case .retry(let primaryAction, let secondaryAction):
            return [
                AlertButton("button 1", action: secondaryAction)
                AlertButton("button 2", action: secondaryAction)
                AlertButton("button 3", action: secondaryAction)
                AlertButton("button 4", action: secondaryAction)
            ]
    }

    // ...
}
```

### Adopt Equatable
You should adopt `Equatable` to use package's `showAlert` method. 
``` Swift
extension SystemAlert: Equatable {
    static func == (lhs: SystemAlert, rhs: SystemAlert) -> Bool {
        return lhs.title == rhs.title
    }
}
```
How to make it `Equatable` depends on you. 


## Notes
However, for some cases, the number of buttons can be different from your expectaion. It's because of Apple's policies related to alert window. There are three main cases:
1. There only has to be one cancel button in alert window
2. Cancel button’s position is fixed
3. Adding destructive button always adds cancel button too

It can even occur a crash in lower version of iOSs. You can check more details in my post [here](https://enebin.medium.com/swiftui-breif-informations-about-apples-alert-window-policy-98fb57fc11cf).
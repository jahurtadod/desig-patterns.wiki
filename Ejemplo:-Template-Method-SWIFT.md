Un ejemplo que podemos usar es el ciclo de vida de UIViewController

```swift
import XCTest
import AVFoundation
import CoreLocation
import Photos

class TemplateMethodRealWorld: XCTestCase {

    func testTemplateMethodReal() {

        let accessors = [CameraAccessor(), MicrophoneAccessor(), PhotoLibraryAccessor()]

        accessors.forEach { item in
            item.requestAccessIfNeeded({ status in
                let message = status ? "You have access to " : "You do not have access to "
                print(message + item.description + "\n")
            })
        }
    }
}

/// Definimos el método plantilla que contiene el esqueleto del algoritmo
class PermissionAccessor: CustomStringConvertible {

    typealias Completion = (Bool) -> ()

    /// El método de la plantilla define el esqueleto de un algoritmo
    func requestAccessIfNeeded(_ completion: @escaping Completion) {

        guard !hasAccess() else { completion(true); return }

        willReceiveAccess()

        requestAccess { status in
            status ? self.didReceiveAcesss() : self.didRejectAcesss()

            completion(status)
        }
    }

    /// Métodos por defecto
    func requestAccess(_ completion: @escaping Completion) {
        fatalError("Should be overridden")
    }

    func hasAccess() -> Bool {
        fatalError("Should be overridden")
    }

    var description: String { return "PermissionAccessor" }

    /// Estos son "ganchos". Las subclases pueden anularlas, pero no es obligatorio
    /// ya que los hooks ya tienen una implementación por defecto (pero vacía). 

    func willReceiveAccess() {}

    func didReceiveAcesss() {}

    func didRejectAcesss() {}
}

/// Las clases concretas tienen que implementar todas las operaciones abstractas de la clase base
class CameraAccessor: PermissionAccessor {

    override func requestAccess(_ completion: @escaping Completion) {
        AVCaptureDevice.requestAccess(for: .video) { status in
            return completion(status)
        }
    }

    override func hasAccess() -> Bool {
        return AVCaptureDevice.authorizationStatus(for: .video) == .authorized
    }

    override var description: String { return "Camera" }
}

class MicrophoneAccessor: PermissionAccessor {

    override func requestAccess(_ completion: @escaping Completion) {
        AVAudioSession.sharedInstance().requestRecordPermission { status in
            completion(status)
        }
    }

    override func hasAccess() -> Bool {
        return AVAudioSession.sharedInstance().recordPermission == .granted
    }

    override var description: String { return "Microphone" }
}

class PhotoLibraryAccessor: PermissionAccessor {

    override func requestAccess(_ completion: @escaping Completion) {
        PHPhotoLibrary.requestAuthorization { status in
            completion(status == .authorized)
        }
    }

    override func hasAccess() -> Bool {
        return PHPhotoLibrary.authorizationStatus() == .authorized
    }

    override var description: String { return "PhotoLibrary" }

    override func didReceiveAcesss() {
        /// Queremos hacer un seguimiento de cuántas personas dan acceso a la Fototeca.
        print("PhotoLibrary Accessor: Receive access. Updating analytics...")
    }

    override func didRejectAcesss() {
        /// ... y también queremos hacer un seguimiento de cuántas personas rechazaron el acceso.
        print("PhotoLibrary Accessor: Rejected with access. Updating analytics...")
    }
}
```
Resultado de la ejecución

```
You have access to Camera

You have access to Microphone

PhotoLibrary Accessor: Rejected with access. Updating analytics...
You do not have access to PhotoLibrary
```

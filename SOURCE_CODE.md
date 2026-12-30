# wertytools source code

## wertytools/Sources/wertytools/AppAuthorGuard.swift
```swift
import Foundation

struct AuthorConfig {
    private static let appBytes: [UInt8] = [119,101,114,116,121,116,111,111,108,115]
    private static let authorBytes: [UInt8] = [107,104,97,115,97,110,111,118]
    private static let channelBytes: [UInt8] = [104,116,116,112,115,58,47,47,116,46,109,101,47,118,105,98,101,99,111,100,101,102,114,101,97,107]
    private static let handleBytes: [UInt8] = [64,118,105,98,101,99,111,100,101,102,114,101,97,107]
    private static let expectedChecksum: UInt32 = 3_471_155_544

    static var appName: String { decode(appBytes) }
    static var author: String { decode(authorBytes) }
    static var channelURL: URL { URL(string: decode(channelBytes))! }
    static var handle: String { decode(handleBytes) }

    static func verifyIntegrity() -> Bool {
        let payload = appBytes + authorBytes + channelBytes + handleBytes
        let checksum = payload.reduce(UInt32(2166136261)) { ($0 ^ UInt32($1)) &* 16777619 }
        return checksum == expectedChecksum && appBytes.count == 10 && authorBytes.count == 8 && channelBytes.count == 26 && handleBytes.count == 13
    }

    private static func decode(_ bytes: [UInt8]) -> String {
        String(decoding: bytes, as: UTF8.self)
    }
}

@MainActor
final class IntegrityGuard: ObservableObject {
    @Published private(set) var isValid = true
    func verify() { isValid = AuthorConfig.verifyIntegrity() }
}
```

## wertytools/Sources/wertytools/BatteryView.swift
```swift
import SwiftUI
import UniformTypeIdentifiers

struct BatteryView: View {
    @StateObject private var battery = BatteryManager()
    @State private var showImporter = false
    @State private var analytics: BatteryAnalytics?
    var body: some View {
        NavigationStack { ScrollView { VStack(spacing: 16) {
            AppHeader(title: "Батарея", subtitle: "Здоровье, циклы и аналитика")
            VStack(spacing: 16) { HStack { Image(systemName: battery.level > 0.2 ? "battery.75percent" : "battery.25percent").font(.system(size: 42)).foregroundStyle(battery.level > 0.2 ? .green : .orange); VStack(alignment: .leading) { Text("Текущий заряд").foregroundStyle(.secondary); Text("\(Int(battery.level*100)) %").font(.system(size: 42, weight: .bold, design: .rounded).monospacedDigit()).contentTransition(.numericText()) }; Spacer() }; HStack { Label(battery.state, systemImage: "bolt.fill"); Spacer(); Text(battery.lowPower ? "Энергосбережение включено" : "Энергосбережение выключено").font(.caption).foregroundStyle(.secondary) } }.padding().liquidGlassCard()
            Button { showImporter = true } label: { Label("Загрузить файл аналитики", systemImage: "doc.badge.plus").frame(maxWidth: .infinity) }.buttonStyle(.borderedProminent).tint(.cyan)
            if let analytics { HStack { analyticsCard("Циклы", "\(analytics.cycles)", "arrow.triangle.2.circlepath"); analyticsCard("Емкость", "\(analytics.capacity) мАч", "bolt.batteryblock"); analyticsCard("Здоровье", "\(analytics.health)%", "heart.fill") } }
            VStack(alignment: .leading, spacing: 12) { Label("Инструкция: где взять файл аналитики?", systemImage: "questionmark.circle.fill").font(.headline); step("1", "Настройки", "gear"); step("2", "Конфиденциальность и безопасность → Аналитика и улучшения", "lock.shield"); step("3", "Данные аналитики → найти свежий Analytics-2026-…ips.ca.synced", "doc.text.magnifyingglass"); step("4", "Поделиться → Сохранить в «Файлы» → выбрать файл здесь", "square.and.arrow.up") }.padding().liquidGlassCard()
        }.padding(.top, 8).padding(.bottom, 100) }.background(AmbientBackground()) }.fileImporter(isPresented: $showImporter, allowedContentTypes: [.data, .json, .plainText], allowsMultipleSelection: false) { result in if case .success(let urls) = result, let url = urls.first, let data = try? Data(contentsOf: url) { analytics = parseBatteryAnalytics(data) } }.onAppear { battery.update() }
    }
    private func analyticsCard(_ title: String, _ value: String, _ icon: String) -> some View { VStack(spacing: 8) { Image(systemName: icon).foregroundStyle(.cyan); Text(value).font(.headline.monospacedDigit()); Text(title).font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity).padding(10).liquidGlassCard(cornerRadius: 16) }
    private func step(_ n: String, _ text: String, _ icon: String) -> some View { HStack(alignment: .top) { Text(n).font(.caption.bold()).frame(width: 24, height: 24).background(.cyan.opacity(0.2), in: Circle()); Image(systemName: icon).foregroundStyle(.cyan).frame(width: 24); Text(text).font(.subheadline); Spacer() } }
}
```

## wertytools/Sources/wertytools/DesignSystem.swift
```swift
import SwiftUI
import UIKit

struct AmbientBackground: View {
    @Environment(\.scenePhase) private var scenePhase
    @State private var animate = false
    let thermalState: ProcessInfo.ThermalState

    init(thermalState: ProcessInfo.ThermalState = ProcessInfo.processInfo.thermalState) {
        self.thermalState = thermalState
    }

    private var colors: [Color] {
        switch thermalState {
        case .serious: return [.orange.opacity(0.55), .red.opacity(0.42), .pink.opacity(0.30)]
        case .critical: return [.red.opacity(0.7), .orange.opacity(0.48), .purple.opacity(0.30)]
        case .fair: return [.cyan.opacity(0.55), .blue.opacity(0.45), .indigo.opacity(0.28)]
        default: return [.teal.opacity(0.55), .blue.opacity(0.48), .cyan.opacity(0.30)]
        }
    }

    var body: some View {
        ZStack {
            Color(red: 0.02, green: 0.02, blue: 0.03).ignoresSafeArea()
            Circle().fill(colors[0]).frame(width: 320, height: 320).blur(radius: 90)
                .offset(x: animate ? -150 : 120, y: animate ? -240 : 230)
            Circle().fill(colors[1]).frame(width: 360, height: 360).blur(radius: 100)
                .offset(x: animate ? 170 : -170, y: animate ? 220 : -180)
            Circle().fill(colors[2]).frame(width: 260, height: 260).blur(radius: 90)
                .offset(x: animate ? -50 : 160, y: animate ? 240 : -220)
        }
        .ignoresSafeArea()
        .onAppear { withAnimation(.easeInOut(duration: 8).repeatForever(autoreverses: true)) { animate = true } }
    }
}

struct LiquidGlassCard: ViewModifier {
    var cornerRadius: CGFloat = 24
    func body(content: Content) -> some View {
        content
            .background(.ultraThinMaterial, in: RoundedRectangle(cornerRadius: cornerRadius, style: .continuous))
            .overlay {
                RoundedRectangle(cornerRadius: cornerRadius, style: .continuous)
                    .stroke(LinearGradient(colors: [.white.opacity(0.45), .white.opacity(0.05), .white.opacity(0.15)], startPoint: .topLeading, endPoint: .bottomTrailing), lineWidth: 1.2)
            }
            .shadow(color: .black.opacity(0.32), radius: 16, y: 8)
    }
}

extension View { func liquidGlassCard(cornerRadius: CGFloat = 24) -> some View { modifier(LiquidGlassCard(cornerRadius: cornerRadius)) } }

struct AuthorCapsule: View {
    var body: some View {
        Link(destination: AuthorConfig.channelURL) {
            Label("by \(AuthorConfig.author) • \(AuthorConfig.handle)", systemImage: "paperplane.fill")
                .font(.caption.weight(.medium))
                .foregroundStyle(.white.opacity(0.92))
                .padding(.horizontal, 12).padding(.vertical, 8)
        }
        .buttonStyle(.plain)
        .liquidGlassCard(cornerRadius: 16)
    }
}

struct AppHeader: View {
    let title: String
    let subtitle: String?
    var body: some View {
        HStack(alignment: .firstTextBaseline) {
            VStack(alignment: .leading, spacing: 3) {
                Text(title).font(.system(.largeTitle, design: .rounded).bold())
                if let subtitle { Text(subtitle).font(.caption).foregroundStyle(.secondary) }
            }
            Spacer()
            AuthorCapsule()
        }
        .padding(.horizontal)
    }
}

struct MetricRow: View {
    let icon: String
    let title: String
    let value: String
    var tint: Color = .cyan
    var body: some View {
        HStack(spacing: 12) {
            Image(systemName: icon).foregroundStyle(tint).frame(width: 24)
            Text(title).foregroundStyle(.secondary)
            Spacer()
            Text(value).font(.headline.monospacedDigit()).contentTransition(.numericText())
        }
    }
}

struct RingGauge: View {
    let value: Double
    let tint: Color
    var body: some View {
        ZStack {
            Circle().stroke(.white.opacity(0.10), lineWidth: 13)
            Circle().trim(from: 0, to: value.clamped(to: 0...1)).stroke(tint.gradient, style: StrokeStyle(lineWidth: 13, lineCap: .round)).rotationEffect(.degrees(-90))
            Text("\(Int(value * 100))%" ).font(.title2.bold().monospacedDigit()).contentTransition(.numericText())
        }
        .animation(.easeOut(duration: 0.5), value: value)
    }
}

extension Comparable { func clamped(to range: ClosedRange<Self>) -> Self { min(max(self, range.lowerBound), range.upperBound) } }
```

## wertytools/Sources/wertytools/GestaltView.swift
```swift
import SwiftUI
import UniformTypeIdentifiers

struct GestaltOption: Identifiable { let id: String; let title: String; let icon: String; let warning: Bool; let help: String }

struct GestaltView: View {
    @State private var values: [String: Bool] = [:]
    @State private var showImporter = false
    @State private var exportDocument: PlistDocument?
    @State private var showExporter = false
    private let options = [
        GestaltOption(id:"dynamicIsland", title:"Dynamic Island", icon:"rectangle.topthird.inset.filled", warning:false, help:"Переключатель интерфейсных возможностей Dynamic Island."),
        GestaltOption(id:"alwaysOn", title:"Always-On Display", icon:"sun.max.fill", warning:true, help:"Требует поддержки дисплея и не меняет возможности железа."),
        GestaltOption(id:"hdr", title:"HDR Photos", icon:"camera.aperture", warning:false, help:"Сохраняет предпочтение HDR для фото."),
        GestaltOption(id:"parallax", title:"Disable Wallpaper Parallax", icon:"square.3.layers.3d", warning:false, help:"Отключает эффект параллакса обоев в настройках приложения."),
        GestaltOption(id:"actionButton", title:"Action Button Settings", icon:"button.programmable", warning:false, help:"Локальное предпочтение для отображения Action Button."),
        GestaltOption(id:"pencil", title:"Apple Pencil Settings", icon:"pencil.and.scribble", warning:false, help:"Параметры совместимости интерфейса с Apple Pencil."),
        GestaltOption(id:"collisionSOS", title:"Collision SOS", icon:"car.side.front.open", warning:false, help:"Настройка отображения подсказки Collision SOS."),
        GestaltOption(id:"internalInstall", title:"Apple Internal Install", icon:"wrench.and.screwdriver", warning:true, help:"Внутренняя возможность Apple. На обычном устройстве игнорируется системой."),
        GestaltOption(id:"internalBundle", title:"Internal Settings Bundle", icon:"shippingbox", warning:true, help:"Внутренняя настройка. Не изменяет системные plist без подписи."),
        GestaltOption(id:"internalStorage", title:"Internal Storage View", icon:"internaldrive", warning:true, help:"Исследовательская опция интерфейса приложения."),
        GestaltOption(id:"securityResearch", title:"Security Research Device Mode", icon:"lock.doc", warning:true, help:"Доступно только специальным устройствам Apple."),
        GestaltOption(id:"ipadMode", title:"Enable iPadOS Mode / Stage Manager", icon:"ipad.landscape", warning:true, help:"Визуальная настройка. Возможности iPadOS зависят от модели и системы.")
    ]
    var body: some View {
        NavigationStack { ScrollView { VStack(spacing: 16) {
            AppHeader(title: "Gestalt", subtitle: "Безопасный редактор локальных предпочтений")
            HStack { Button { showImporter = true } label: { Label("Импорт .plist", systemImage: "square.and.arrow.down") }.buttonStyle(.bordered); Button { exportDocument = PlistDocument(dictionary: values); showExporter = true } label: { Label("Экспорт", systemImage: "square.and.arrow.up") }.buttonStyle(.bordered); Button(role: .destructive) { values.removeAll(); save() } label: { Image(systemName: "trash") }.buttonStyle(.bordered) }.padding(.horizontal)
            ForEach(options) { option in HStack { Image(systemName: option.icon).foregroundStyle(option.warning ? .orange : .cyan).frame(width: 25); VStack(alignment: .leading) { Text(option.title); if option.warning { Text("⚠️ системное ограничение").font(.caption).foregroundStyle(.orange) } }; Spacer(); Button { } label: { Image(systemName: "info.circle") }.buttonStyle(.plain).popover(isPresented: .constant(false)) { Text(option.help).padding() }; Toggle("", isOn: Binding(get: { values[option.id] ?? false }, set: { values[option.id] = $0; save() })).labelsHidden().tint(.cyan) }.padding().liquidGlassCard(cornerRadius: 18) }
            Text("Изменения хранятся только в локальном CacheExtra приложения. iOS не предоставляет публичного API для записи системного MobileGestalt, поэтому эти переключатели не изменяют прошивку или безопасность устройства.").font(.footnote).foregroundStyle(.secondary).padding(.horizontal)
        }.padding(.top, 8).padding(.bottom, 100) }.background(AmbientBackground()) }.fileImporter(isPresented: $showImporter, allowedContentTypes: [.propertyList], allowsMultipleSelection: false) { result in if case .success(let urls) = result, let url = urls.first, let data = try? Data(contentsOf: url), let object = try? PropertyListSerialization.propertyList(from: data, format: nil) as? [String: Bool] { values = object } }.fileExporter(isPresented: $showExporter, document: exportDocument, contentType: .propertyList, defaultFilename: "CacheExtra.plist") { _ in }
    }
    private func save() { UserDefaults.standard.set(values, forKey: "CacheExtra") }
}

struct PlistDocument: FileDocument {
    static var readableContentTypes: [UTType] { [.propertyList] }
    var dictionary: [String: Bool]
    init(dictionary: [String: Bool]) { self.dictionary = dictionary }
    init(configuration: ReadConfiguration) throws { dictionary = (try PropertyListSerialization.propertyList(from: configuration.file.regularFileContents ?? Data(), format: nil) as? [String: Bool]) ?? [:] }
    func fileWrapper(configuration: WriteConfiguration) throws -> FileWrapper { FileWrapper(regularFileWithContents: try PropertyListSerialization.data(fromPropertyList: dictionary, format: .xml, options: 0)) }
}
```

## wertytools/Sources/wertytools/Managers.swift
```swift
import Foundation
import SwiftUI
import Darwin
import Darwin.Mach
import Network
import UIKit

struct MemorySnapshot { var total: UInt64 = 0; var free: UInt64 = 0; var active: UInt64 = 0; var compressed: UInt64 = 0 }
struct DiskSnapshot { var free: Int64 = 0; var total: Int64 = 0 }

@MainActor
final class SystemMetricsManager: ObservableObject {
    @Published var cpuUsage = 0.0
    @Published var cpuHistory: [Double] = Array(repeating: 0, count: 30)
    @Published var memory = MemorySnapshot()
    @Published var disk = DiskSnapshot()
    @Published var thermalState = ProcessInfo.processInfo.thermalState
    private var timer: Timer?
    private var previousCPU: (user: UInt64, system: UInt64, idle: UInt64, nice: UInt64)?

    func start() {
        guard timer == nil else { return }
        update()
        timer = Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { [weak self] _ in self?.update() }
    }
    func stop() { timer?.invalidate(); timer = nil }
    func update() {
        cpuUsage = readCPUUsage()
        cpuHistory.append(cpuUsage); if cpuHistory.count > 30 { cpuHistory.removeFirst() }
        memory = readMemory(); disk = readDisk(); thermalState = ProcessInfo.processInfo.thermalState
    }
    private func readCPUUsage() -> Double {
        var count: mach_msg_type_number_t = 0; var info: processor_info_array_t?
        var numCPU: mach_msg_type_number_t = 0
        let result = host_processor_info(mach_host_self(), PROCESSOR_CPU_LOAD_INFO, &numCPU, &info, &count)
        guard result == KERN_SUCCESS, let info else { return 0 }
        defer { vm_deallocate(mach_task_self_, vm_address_t(bitPattern: info), vm_size_t(count * MemoryLayout<integer_t>.stride)) }
        var user: UInt64 = 0, system: UInt64 = 0, idle: UInt64 = 0, nice: UInt64 = 0
        for i in 0..<Int(numCPU) { let base = i * Int(CPU_STATE_MAX); user += UInt64(info[base + Int(CPU_STATE_USER)]); system += UInt64(info[base + Int(CPU_STATE_SYSTEM)]); idle += UInt64(info[base + Int(CPU_STATE_IDLE)]); nice += UInt64(info[base + Int(CPU_STATE_NICE)]) }
        defer { previousCPU = (user, system, idle, nice) }
        guard let old = previousCPU else { return 0 }
        let total = (user-old.user)+(system-old.system)+(idle-old.idle)+(nice-old.nice)
        return total == 0 ? 0 : Double((user-old.user)+(system-old.system)+(nice-old.nice)) / Double(total)
    }
    private func readMemory() -> MemorySnapshot {
        var stats = vm_statistics64(); var count = mach_msg_type_number_t(MemoryLayout<vm_statistics64_data_t>.size / MemoryLayout<integer_t>.size)
        let result = withUnsafeMutablePointer(to: &stats) { ptr in ptr.withMemoryRebound(to: integer_t.self, capacity: Int(count)) { host_statistics64(mach_host_self(), HOST_VM_INFO64, $0, &count) } }
        guard result == KERN_SUCCESS else { return MemorySnapshot() }
        let page = UInt64(vm_kernel_page_size)
        let total = ProcessInfo.processInfo.physicalMemory
        let free = UInt64(stats.free_count) * page
        return MemorySnapshot(total: total, free: free, active: UInt64(stats.active_count) * page, compressed: UInt64(stats.compressor_page_count) * page)
    }
    private func readDisk() -> DiskSnapshot {
        let values = try? FileManager.default.attributesOfFileSystem(forPath: NSHomeDirectory())
        return DiskSnapshot(free: values?[.systemFreeSize] as? Int64 ?? 0, total: values?[.systemSize] as? Int64 ?? 0)
    }
}

struct DevicePassport {
    let model: String; let chip: String; let architecture: String; let region: String; let build: String; let cores: Int
    static var current: DevicePassport {
        let p = UIDevice.current
        let model = gestalt("ProductType") ?? sysctlString("hw.machine") ?? p.model
        let arch = sysctlString("hw.optional.arm64") == "1" ? "ARM64" : "Universal"
        let chip = gestalt("HardwarePlatform") ?? sysctlString("hw.model") ?? "Apple Silicon"
        let region = gestalt("RegionInfo") ?? Locale.current.region?.identifier ?? "—"
        let build = gestalt("BuildVersion") ?? p.systemVersion
        return DevicePassport(model: model, chip: chip, architecture: arch, region: region, build: build, cores: ProcessInfo.processInfo.processorCount)
    }
    private static func gestalt(_ key: String) -> String? {
        guard let handle = dlopen("/usr/lib/libMobileGestalt.dylib", RTLD_LAZY), let symbol = dlsym(handle, "MGCopyAnswer") else { return nil }
        defer { dlclose(handle) }
        typealias CopyAnswer = @convention(c) (CFString) -> Unmanaged<CFTypeRef>?
        let function = unsafeBitCast(symbol, to: CopyAnswer.self)
        guard let unmanaged = function(key as CFString) else { return nil }
        return String(describing: unmanaged.takeRetainedValue())
    }
    private static func sysctlString(_ name: String) -> String? { var size = 0; guard sysctlbyname(name, nil, &size, nil, 0) == 0 else { return nil }; var data = [CChar](repeating: 0, count: size); guard sysctlbyname(name, &data, &size, nil, 0) == 0 else { return nil }; return String(cString: data) }
}

final class UploadProgressDelegate: NSObject, URLSessionTaskDelegate {
    private(set) var sentBytes: Int64 = 0
    private(set) var expectedBytes: Int64 = 0
    func urlSession(_ session: URLSession, task: URLSessionTask, didSendBodyData bytesSent: Int64, totalBytesSent: Int64, totalBytesExpectedToSend: Int64) {
        sentBytes = totalBytesSent
        expectedBytes = totalBytesExpectedToSend
    }
}

@MainActor
final class NetworkManager: ObservableObject {
    @Published var interfaceName = "Определяется…"; @Published var ping = 0.0; @Published var jitter = 0.0; @Published var download = 0.0; @Published var upload = 0.0; @Published var progress = 0.0; @Published var isRunning = false
    private let monitor = NWPathMonitor(); private let queue = DispatchQueue(label: "network-monitor")
    init() { monitor.pathUpdateHandler = { [weak self] path in Task { @MainActor in self?.interfaceName = path.usesInterfaceType(.wifi) ? "Wi‑Fi" : path.usesInterfaceType(.cellular) ? "Сотовая сеть" : path.status == .satisfied ? "Другая сеть" : "Нет сети" } }; monitor.start(queue: queue) }
    deinit { monitor.cancel() }
    func runTest() {
        guard !isRunning else { return }; isRunning = true; progress = 0
        Task { @MainActor in
            defer { isRunning = false; progress = 1 }
            var samples: [Double] = []
            for _ in 0..<5 { let start = Date(); _ = try? await URLSession.shared.data(for: URLRequest(url: URL(string: "https://1.1.1.1")!)); samples.append(Date().timeIntervalSince(start) * 1000); try? await Task.sleep(for: .milliseconds(50)) }
            let usable = Array(samples.dropFirst()); ping = usable.reduce(0,+) / Double(max(1, usable.count)); jitter = usable.dropFirst().enumerated().reduce(0) { $0 + abs(usable[$1.offset+1] - usable[$1.offset]) } / Double(max(1, usable.count - 1)); progress = 0.25
            let start = Date(); let urls = (0..<3).map { _ in URL(string: "https://speed.cloudflare.com/__down?bytes=5000000")! }; let data = await withTaskGroup(of: Int.self, returning: Int.self) { group in for url in urls { group.addTask { ((try? await URLSession.shared.data(from: url))?.0.count) ?? 0 }; }; var total = 0; for await bytes in group { total += bytes }; return total }; download = Double(data * 8) / max(0.1, Date().timeIntervalSince(start)) / 1_000_000; progress = 0.7
            let body = Data(repeating: 7, count: 10_000_000); var request = URLRequest(url: URL(string: "https://speed.cloudflare.com/__up")!); request.httpMethod = "POST"; request.setValue("application/octet-stream", forHTTPHeaderField: "Content-Type"); let upStart = Date(); let uploadDelegate = UploadProgressDelegate(); let uploadSession = URLSession(configuration: .ephemeral, delegate: uploadDelegate, delegateQueue: nil); _ = try? await uploadSession.upload(for: request, from: body); uploadSession.finishTasksAndInvalidate(); upload = Double(body.count * 8) / max(0.1, Date().timeIntervalSince(upStart)) / 1_000_000
        }
    }
}

@MainActor
final class BatteryManager: ObservableObject {
    @Published var level = 0.0; @Published var state = "Не подключено"; @Published var lowPower = false
    init() { UIDevice.current.isBatteryMonitoringEnabled = true; update() }
    func update() { level = max(0, Double(UIDevice.current.batteryLevel)); state = switch UIDevice.current.batteryState { case .charging: "Заряжается"; case .full: "Полностью заряжено"; case .unplugged: "Не подключено"; default: "Неизвестно" }; lowPower = ProcessInfo.processInfo.isLowPowerModeEnabled }
}

struct BatteryAnalytics { var cycles: Int; var capacity: Int; var health: Int; var peak: String }
func parseBatteryAnalytics(_ data: Data) -> BatteryAnalytics? {
    guard let text = String(data: data, encoding: .utf8) else { return nil }
    func number(_ keys: [String]) -> Double? { for key in keys { let pattern = "\\\"?\(key)\\\"?\\s*[:=]\\s*([0-9.]+)"; if let r = try? NSRegularExpression(pattern: pattern), let m = r.firstMatch(in: text, range: NSRange(text.startIndex..., in: text)), let range = Range(m.range(at: 1), in: text) { return Double(text[range]) } }; return nil }
    let cycles = Int(number(["last_value_CycleCount", "CycleCount"]) ?? 0); let cap = Int(number(["last_value_NominalChargeCapacity", "NominalChargeCapacity"]) ?? 0); let design = number(["DesignCapacity"]) ?? Double(max(cap, 1)); guard cycles > 0 || cap > 0 else { return nil }; return BatteryAnalytics(cycles: cycles, capacity: cap, health: Int((Double(cap) / max(1, design) * 100).clamped(to: 0...100)), peak: "Поддерживается")
}
```

## wertytools/Sources/wertytools/NetworkView.swift
```swift
import SwiftUI

struct NetworkView: View {
    @StateObject private var network = NetworkManager()
    private var score: Double { min(1, max(network.download, network.upload) / 300) }
    var body: some View {
        NavigationStack { ScrollView { VStack(spacing: 16) {
            AppHeader(title: "Сеть", subtitle: network.interfaceName)
            VStack(spacing: 18) { ZStack { Circle().trim(from: 0.15, to: 0.85).stroke(.white.opacity(0.1), style: StrokeStyle(lineWidth: 18, lineCap: .round)).rotationEffect(.degrees(90)); Circle().trim(from: 0.15, to: 0.15 + 0.7 * score).stroke(.cyan.gradient, style: StrokeStyle(lineWidth: 18, lineCap: .round)).rotationEffect(.degrees(90)); VStack { Text("\(Int(max(network.download, network.upload)))").font(.system(size: 44, weight: .bold, design: .rounded).monospacedDigit()).contentTransition(.numericText()); Text("Мбит/с").foregroundStyle(.secondary) } }.frame(width: 250, height: 150).clipped(); Button { network.runTest() } label: { Label(network.isRunning ? "Тест выполняется…" : "Запустить тест", systemImage: network.isRunning ? "stopwatch" : "play.fill").frame(maxWidth: .infinity) }.buttonStyle(.borderedProminent).tint(.cyan).disabled(network.isRunning); ProgressView(value: network.progress).tint(.cyan) }.padding().liquidGlassCard()
            HStack { MetricRow(icon:"waveform.path.ecg", title:"Ping", value:"\(Int(network.ping)) мс", tint:.green); MetricRow(icon:"arrow.triangle.branch", title:"Jitter", value:"\(Int(network.jitter)) мс", tint:.orange) }.padding().liquidGlassCard()
            HStack { MetricRow(icon:"arrow.down.circle", title:"Download", value:"\(network.download, specifier: "%.1f") Мбит/с", tint:.cyan); MetricRow(icon:"arrow.up.circle", title:"Upload", value:"\(network.upload, specifier: "%.1f") Мбит/с", tint:.purple) }.padding().liquidGlassCard()
            Text("Ориентиры: Ping до 30 мс — отлично, Jitter до 10 мс — стабильно, скорость выше 100 Мбит/с подходит для потокового видео и больших загрузок.").font(.footnote).foregroundStyle(.secondary).padding(.horizontal)
        }.padding(.top, 8).padding(.bottom, 100) }.background(AmbientBackground()) }
    }
}
```

## wertytools/Sources/wertytools/OptimizationView.swift
```swift
import SwiftUI
import UIKit

struct OptimizationView: View {
    @AppStorage("reduceMotion") private var reduceMotion = false
    @AppStorage("backgroundRefresh") private var backgroundRefresh = true
    @AppStorage("autoDownloads") private var autoDownloads = true
    @State private var isCleaning = false
    @State private var result = ""
    private var smoothness: Int { [!reduceMotion, !backgroundRefresh, !autoDownloads].filter { $0 }.count * 33 + 1 }
    var body: some View {
        NavigationStack { ScrollView { VStack(spacing: 16) {
            AppHeader(title: "Оптимизация", subtitle: "Ускорение iOS без джейлбрейка")
            VStack(spacing: 14) { Image(systemName: isCleaning ? "arrow.2.circlepath" : "memorychip").font(.system(size: 54)).foregroundStyle(.cyan).rotationEffect(.degrees(isCleaning ? 360 : 0)); Button { cleanMemory() } label: { Text(isCleaning ? "Освобождение…" : "Освободить оперативную память").frame(maxWidth: .infinity) }.buttonStyle(.borderedProminent).tint(.cyan); if !result.isEmpty { Text(result).font(.footnote).foregroundStyle(.secondary) } }.padding().liquidGlassCard()
            VStack(alignment: .leading, spacing: 12) { HStack { Text("Индекс плавности").font(.headline); Spacer(); Text("\(smoothness)%").font(.title2.bold().monospacedDigit()).foregroundStyle(.cyan) }; checklist("Уменьшить движение", "reduceMotion", $reduceMotion); checklist("Отключить обновление контента в фоне", "backgroundRefresh", $backgroundRefresh); checklist("Отключить автоматические загрузки", "autoDownloads", $autoDownloads); Button { UIApplication.shared.open(URL(string: UIApplication.openSettingsURLString)!) } label: { Label("Открыть Настройки", systemImage: "gear") }.buttonStyle(.bordered) }.padding().liquidGlassCard()
            Text("Очистка выделяет небольшой временный буфер и сразу освобождает его. iOS сама управляет кэшами и не позволяет безопасно выгружать память других приложений.").font(.footnote).foregroundStyle(.secondary).padding(.horizontal)
        }.padding(.top, 8).padding(.bottom, 100) }.background(AmbientBackground()) }
    }
    private func checklist(_ title: String, _ key: String, _ binding: Binding<Bool>) -> some View { Toggle(isOn: binding) { Label(title, systemImage: key == "reduceMotion" ? "figure.walk.motion" : key == "backgroundRefresh" ? "arrow.clockwise" : "arrow.down.circle") }.tint(.cyan) }
    private func cleanMemory() { guard !isCleaning else { return }; isCleaning = true; let before = ProcessInfo.processInfo.physicalMemory; Task { @MainActor in var blocks: [UnsafeMutableRawPointer] = []; for _ in 0..<4 { if let p = malloc(4 * 1024 * 1024) { blocks.append(p) }; try? await Task.sleep(for: .milliseconds(90)) }; for p in blocks { free(p) }; let after = ProcessInfo.processInfo.physicalMemory; result = "Буфер очищен • доступно системной памяти: \(ByteCountFormatter.string(fromByteCount: Int64(before), countStyle: .memory)) → \(ByteCountFormatter.string(fromByteCount: Int64(after), countStyle: .memory))"; withAnimation(.easeOut) { isCleaning = false } } }
}
```

## wertytools/Sources/wertytools/SplashScreenView.swift
```swift
import SwiftUI
import UIKit

struct SplashScreenView: View {
    @State private var reveal = false
    @State private var shine = false
    @State private var showText = false
    let onFinished: () -> Void

    var body: some View {
        ZStack {
            Color(red: 0.02, green: 0.02, blue: 0.03).ignoresSafeArea()
            Circle().fill(.teal.opacity(0.45)).frame(width: 330).blur(radius: 90).offset(x: -130, y: -190).rotationEffect(.degrees(shine ? 18 : -18))
            Circle().fill(.blue.opacity(0.50)).frame(width: 380).blur(radius: 100).offset(x: 150, y: 190).rotationEffect(.degrees(shine ? -16 : 16))
            VStack(spacing: 18) {
                ZStack {
                    RoundedRectangle(cornerRadius: 30, style: .continuous).fill(.ultraThinMaterial).frame(width: 112, height: 112)
                    Image(systemName: "cpu.fill") .font(.system(size: 48, weight: .semibold)).foregroundStyle(.white, .cyan)
                    LinearGradient(colors: [.clear, .white.opacity(0.6), .clear], startPoint: .topLeading, endPoint: .bottomTrailing)
                        .frame(width: 180, height: 35).rotationEffect(.degrees(-35)).offset(x: shine ? 150 : -150).mask(RoundedRectangle(cornerRadius: 30))
                }
                .liquidGlassCard(cornerRadius: 30)
                .scaleEffect(reveal ? 1 : 0.8).blur(radius: reveal ? 0 : 20)
                VStack(spacing: 10) {
                    Text(AuthorConfig.appName).font(.system(size: 35, weight: .heavy, design: .monospaced))
                    AuthorCapsule()
                }
                .offset(y: showText ? 0 : 28).opacity(showText ? 1 : 0)
            }
        }
        .onAppear {
            withAnimation(.spring(response: 0.7, dampingFraction: 0.75)) { reveal = true }
            withAnimation(.easeInOut(duration: 1.15).delay(0.15)) { shine = true }
            withAnimation(.easeOut(duration: 0.65).delay(0.4)) { showText = true }
            let generator = UIImpactFeedbackGenerator(style: .soft); generator.prepare()
            DispatchQueue.main.asyncAfter(deadline: .now() + 0.55) { generator.impactOccurred() }
            DispatchQueue.main.asyncAfter(deadline: .now() + 2.2) { onFinished() }
        }
    }
}
```

## wertytools/Sources/wertytools/SystemView.swift
```swift
import SwiftUI

struct SystemView: View {
    @StateObject private var metrics = SystemMetricsManager()
    private var memoryUsedRatio: Double { guard metrics.memory.total > 0 else { return 0 }; return 1 - Double(metrics.memory.free) / Double(metrics.memory.total) }
    private var diskFreeRatio: Double { guard metrics.disk.total > 0 else { return 0 }; return Double(metrics.disk.free) / Double(metrics.disk.total) }
    private var thermalTitle: String { switch metrics.thermalState { case .nominal: "Норма"; case .fair: "Легкий нагрев"; case .serious: "Троттлинг"; case .critical: "Критично"; @unknown default: "Неизвестно" } }
    private var thermalColor: Color { switch metrics.thermalState { case .nominal: .green; case .fair: .yellow; case .serious: .orange; case .critical: .red; @unknown default: .gray } }
    var body: some View {
        NavigationStack { ScrollView { VStack(spacing: 16) {
            AppHeader(title: "Система", subtitle: "CPU, память и железо")
            VStack(alignment: .leading, spacing: 12) { HStack { Label("CPU", systemImage: "cpu"); Spacer(); Text("\(Int(metrics.cpuUsage * 100)) %").font(.title2.bold().monospacedDigit()).contentTransition(.numericText()) }; GeometryReader { geo in Path { path in for (index, point) in metrics.cpuHistory.enumerated() { let x = geo.size.width * CGFloat(index) / CGFloat(max(1, metrics.cpuHistory.count-1)); let y = geo.size.height * (1 - point.clamped(to: 0...1)); if index == 0 { path.move(to: CGPoint(x:x,y:y)) } else { path.addLine(to: CGPoint(x:x,y:y)) } } }.stroke(.cyan.gradient, style: StrokeStyle(lineWidth: 3, lineCap: .round, lineJoin: .round)) }.frame(height: 110); HStack { Text("Нагрев"); Spacer(); Text(thermalTitle).foregroundStyle(thermalColor).padding(.horizontal, 10).padding(.vertical, 5).background(thermalColor.opacity(0.18), in: Capsule()) } }.padding().liquidGlassCard()
            HStack(spacing: 12) { VStack(spacing: 12) { RingGauge(value: memoryUsedRatio, tint: .cyan).frame(width: 120, height: 120); Text("RAM").font(.headline); Text("Свободно \(formatGB(metrics.memory.free)) / \(formatGB(metrics.memory.total))").font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity).padding().liquidGlassCard(); VStack(spacing: 12) { RingGauge(value: diskFreeRatio, tint: .mint).frame(width: 120, height: 120); Text("Диск свободен").font(.headline); Text(formatGB(UInt64(max(0, metrics.disk.free))) + " из " + formatGB(UInt64(max(0, metrics.disk.total)))).font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity).padding().liquidGlassCard() }
            let p = DevicePassport.current
            VStack(alignment: .leading, spacing: 12) { Text("Паспорт устройства").font(.headline); MetricRow(icon:"iphone", title:"Модель", value:p.model); MetricRow(icon:"cpu", title:"Чип", value:p.chip); MetricRow(icon:"memorychip", title:"Архитектура", value:p.architecture); MetricRow(icon:"globe", title:"Регион", value:p.region); MetricRow(icon:"hammer", title:"iOS", value:p.build); MetricRow(icon:"square.stack.3d.up", title:"Ядра CPU", value:"\(p.cores)") }.padding().liquidGlassCard()
            Text("Перегрев снижает частоты процессора, а заполнение накопителя выше 90% уменьшает запас для временных файлов и может вызывать задержки интерфейса.").font(.footnote).foregroundStyle(.secondary).padding(.horizontal)
        }.padding(.top, 8).padding(.bottom, 100) }.background(AmbientBackground(thermalState: metrics.thermalState)) }.onAppear { metrics.start() }.onDisappear { metrics.stop() }
    }
    private func formatGB(_ bytes: UInt64) -> String { ByteCountFormatter.string(fromByteCount: Int64(bytes), countStyle: .file) }
}
```

## wertytools/Sources/wertytools/wertytoolsApp.swift
```swift
import SwiftUI

@main
struct wertytoolsApp: App {
    @StateObject private var guardState = IntegrityGuard()
    @State private var showSplash = true
    var body: some Scene {
        WindowGroup {
            ZStack {
                MainTabView(guardState: guardState)
                if showSplash {
                    SplashScreenView { withAnimation(.easeOut(duration: 0.45)) { showSplash = false } }
                        .transition(.opacity.combined(with: .scale(scale: 1.08)))
                        .zIndex(2)
                }
                if !guardState.isValid { TamperWarningView() .zIndex(3) }
            }
            .preferredColorScheme(.dark)
            .onAppear { guardState.verify() }
        }
    }
}

struct TamperWarningView: View {
    var body: some View {
        ZStack { Color.black.ignoresSafeArea(); VStack(spacing: 18) { Image(systemName: "exclamationmark.shield.fill").font(.system(size: 58)).foregroundStyle(.red); Text("Проверка целостности не пройдена").font(.title2.bold()); Text("Интерфейс заблокирован. Используйте оригинальную сборку приложения.").multilineTextAlignment(.center).foregroundStyle(.secondary); AuthorCapsule() }.padding(28).liquidGlassCard() }.transition(.opacity)
    }
}

struct MainTabView: View {
    @ObservedObject var guardState: IntegrityGuard
    @State private var selection = 0
    var body: some View {
        TabView(selection: $selection) {
            SystemView().tabItem { Label("Система", systemImage: "cpu") }.tag(0)
            BatteryView().tabItem { Label("Батарея", systemImage: "battery.75percent") }.tag(1)
            NetworkView().tabItem { Label("Сеть", systemImage: "speedometer") }.tag(2)
            OptimizationView().tabItem { Label("Оптимизация", systemImage: "wand.and.stars") }.tag(3)
            GestaltView().tabItem { Label("Gestalt", systemImage: "slider.horizontal.3") }.tag(4)
        }
        .background(AmbientBackground())
        .onChange(of: selection) { _, _ in guardState.verify() }
        .overlay(alignment: .bottom) { AuthorCapsule().padding(.bottom, 54) }
    }
}
```

## wertytools/Info.plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
<key>CFBundleDisplayName</key><string>wertytools</string>
<key>CFBundleIdentifier</key><string>com.khasanov.wertytools</string>
<key>CFBundleName</key><string>wertytools</string>
<key>CFBundlePackageType</key><string>APPL</string>
<key>CFBundleShortVersionString</key><string>1.0</string>
<key>CFBundleVersion</key><string>1</string>
<key>LSRequiresIPhoneOS</key><true/>
<key>UILaunchScreen</key><dict/>
<key>UIUserInterfaceStyle</key><string>Dark</string>
<key>NSAppTransportSecurity</key><dict><key>NSAllowsArbitraryLoads</key><true/></dict>
<key>UISupportsDocumentBrowser</key><true/>
<key>LSSupportsOpeningDocumentsInPlace</key><true/>
</dict></plist>
```

## wertytools/project.yml
```yaml
name: wertytools
options:
  deploymentTarget:
    iOS: "17.0"
  bundleIdPrefix: com.khasanov
  createIntermediateGroups: true
settings:
  base:
    SWIFT_VERSION: 5.9
    CODE_SIGNING_ALLOWED: NO
    CODE_SIGNING_REQUIRED: NO
targets:
  wertytools:
    type: application
    platform: iOS
    deploymentTarget: "17.0"
    sources:
      - path: Sources/wertytools
    info:
      path: Info.plist
    settings:
      base:
        PRODUCT_BUNDLE_IDENTIFIER: com.khasanov.wertytools
        INFOPLIST_FILE: Info.plist
        CODE_SIGNING_ALLOWED: NO
        CODE_SIGNING_REQUIRED: NO
        SWIFT_STRICT_CONCURRENCY: minimal
```

## wertytools/.github/workflows/build.yml
```yaml
name: Build wertytools
on:
  workflow_dispatch:
  push:
    branches: [ main, master ]
jobs:
  build:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v4
      - name: Install XcodeGen
        run: brew install xcodegen
      - name: Generate project
        run: xcodegen generate
      - name: Build unsigned
        run: xcodebuild -project wertytools.xcodeproj -scheme wertytools -sdk iphoneos -configuration Release CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO -derivedDataPath build CODE_SIGN_IDENTITY=""
      - name: Package app
        run: cd build/Build/Products/Release-iphoneos && zip -r "$GITHUB_WORKSPACE/wertytools-unsigned.zip" wertytools.app
      - uses: actions/upload-artifact@v4
        with:
          name: wertytools-unsigned
          path: wertytools-unsigned.zip
```

//
//  ContentView.swift
//  hack 2.5
//
//  Created by anuonyam on 2/7/26.
//

import SwiftUI
import Combine

// Shared model for EmotiClass check-ins
final class CheckInStore: ObservableObject {
    static let shared = CheckInStore()
    @Published var entries: [CheckInEntry] = []
}

struct CheckInEntry: Identifiable, Hashable {
    let id = UUID()
    let date: Date
    let mood: String?
    let interests: [String]
    let note: String
    let needsSupport: Bool
}

// App-wide calming settings and progress
final class AppState: ObservableObject {
    static let shared = AppState()
    @Published var distractionFreeMode: Bool = false
    @Published var reduceMotion: Bool = false
    @Published var highContrast: Bool = false
    @Published var largeTextMode: Bool = false
    @Published var quietMode: Bool = false
    @Published var checkInCount: Int = 0
    @Published var streakDays: Int = 0
    @Published var lastCheckInDay: DateComponents? = nil
    @Published var routineItems: [RoutineItem] = [
        RoutineItem(title: "Breathing", completed: false),
        RoutineItem(title: "Stretch", completed: false),
        RoutineItem(title: "Gratitude", completed: false)
    ]
}

struct RoutineItem: Identifiable, Hashable {
    let id = UUID()
    let title: String
    var completed: Bool
}

// New local models for LearnHub
struct HelpMessage: Identifiable, Hashable {
    let id = UUID()
    let date: Date
    let subject: String
    let body: String
    let recipient: String
}

struct StudyBuddy: Identifiable, Hashable {
    let id = UUID()
    let name: String
    let subjects: [String]
    let interests: [String]
}

struct ContentView: View {
    @StateObject private var store = CheckInStore.shared
    @StateObject private var appState = AppState.shared
    
    var body: some View {
        TabView {
            StorySphereView()
                .tabItem {
                    Label("StorySphere", systemImage: "globe")
                }

            EmotiClassView()
                .tabItem {
                    Label("EmotiClass", systemImage: "face.smiling")
                }

            CodeQuestView()
                .tabItem {
                    Label("CodeQuest", systemImage: "hammer")
                }
            
            CalmCenterView()
                .tabItem {
                    Label("Calm", systemImage: "wind")
                }
            
            LearnHubView()
                .tabItem {
                    Label("Learn", systemImage: "book")
                }
            
            TeacherDashboardView()
                .tabItem {
                    Label("Teacher", systemImage: "tablecells")
                }
        }
        .tint(.accentColor)
        .environment(\.sizeCategory, appState.largeTextMode ? .accessibilityExtraExtraExtraLarge : .large)
        .preferredColorScheme(appState.highContrast ? .dark : nil)
        .opacity(appState.quietMode ? 0.9 : 1.0)
        .animation(appState.reduceMotion ? .none : .default, value: appState.reduceMotion)
        .environmentObject(store)
        .environmentObject(appState)
        .toolbar {
            ToolbarItem(placement: .topBarTrailing) {
                // Replace this URL with your real website/TestFlight/App Store link
                let projectURL = URL(string: "https://example.com/my-project")!
                ShareLink(item: projectURL) {
                    Image(systemName: "square.and.arrow.up")
                }
                .accessibilityLabel("Share Project")
            }
        }
    }
}

// MARK: - StorySphere (Collaborative, 360° story creation prototype)
struct StorySphereView: View {
    @State private var theme: String = "A day when the school turned into a jungle"
    @State private var prompt: String = ""
    @State private var storyBeats: [String] = []

    var body: some View {
        NavigationStack {
            VStack(spacing: 16) {
                Text("Story Theme")
                    .font(.title2).bold()
                    .accessibilityAddTraits(.isHeader)
                TextField("Enter a theme...", text: $theme)
                    .textFieldStyle(.roundedBorder)
                    .textInputAutocapitalization(.sentences)

                Text("Add a story beat (1–2 sentences)")
                    .font(.subheadline)
                HStack {
                    TextField("Once we opened the doors...", text: $prompt)
                        .textFieldStyle(.roundedBorder)
                        .textInputAutocapitalization(.sentences)
                        .submitLabel(.done)
                    Button("Add") {
                        let trimmed = prompt.trimmingCharacters(in: .whitespacesAndNewlines)
                        guard !trimmed.isEmpty else { return }
                        withAnimation { storyBeats.append(trimmed) }
                        prompt = ""
                    }
                    .buttonStyle(.borderedProminent)
                    .accessibilityLabel("Add story beat")
                    .accessibilityHint("Adds your sentence to the story")
                }

                if storyBeats.isEmpty {
                    ContentUnavailableView("No beats yet", systemImage: "text.badge.plus", description: Text("Start the story with your first beat!"))
                } else {
                    List {
                        Section(header: Text("Beats for \(theme)")) {
                            ForEach(Array(storyBeats.enumerated()), id: \.offset) { index, beat in
                                HStack(alignment: .top) {
                                    Text("\(index + 1).").bold()
                                    Text(beat)
                                }
                            }
                            .onDelete { offsets in
                                storyBeats.remove(atOffsets: offsets)
                            }
                        }
                    }
                }

                // Placeholder for 360° preview concept
                VStack(spacing: 8) {
                    Text("360° Preview (Concept)")
                        .font(.headline)
                    Text("Imagine each beat as a point around a sphere. Swipe to rotate and tap to zoom into moments.")
                        .font(.footnote)
                        .multilineTextAlignment(.center)
                        .foregroundStyle(.secondary)
                }
                .padding(.top, 4)

                Spacer(minLength: 0)
            }
            .padding()
            .accessibilityElement(children: .contain)
            .navigationTitle("StorySphere")
            .toolbar { EditButton() }
        }
    }
}

// MARK: - EmotiClass (AI-based social-emotional check-ins prototype)
struct EmotiClassView: View {
    @EnvironmentObject private var store: CheckInStore
    @EnvironmentObject private var app: AppState
    
    @State private var selectedMood: String? = nil
    @State private var note: String = ""
    @State private var showReward: Bool = false

    // NEW: Interests catalog and selections
    private let interestCatalog: [String] = [
        "Sports", "Art", "Music", "Gaming", "Reading", "Science",
        "Nature", "Animals", "Cooking", "Dance", "Coding", "Helping Others"
    ]
    @State private var selectedInterests: Set<String> = []

    private let moods = [
        ("😀", "Happy"), ("😬", "Nervous"), ("😢", "Sad"), ("😡", "Frustrated"), ("😎", "Confident"), ("🤔", "Curious")
    ]

    var body: some View {
        NavigationStack {
            ScrollView { // changed to ScrollView to fit more content comfortably
                VStack(spacing: 16) {
                    Text("How are you feeling today?")
                        .font(.title2).bold()
                        .accessibilityAddTraits(.isHeader)

                    // Mood grid
                    LazyVGrid(columns: Array(repeating: GridItem(.flexible(), spacing: 12), count: 3), spacing: 12) {
                        ForEach(moods, id: \.1) { emoji, label in
                            Button {
                                selectedMood = label
                            } label: {
                                VStack {
                                    Text(emoji).font(.largeTitle)
                                    Text(label).font(.caption)
                                }
                                .frame(maxWidth: .infinity)
                                .frame(minHeight: 60)
                                .padding()
                                .background(selectedMood == label ? Color.accentColor.opacity(0.2) : Color.secondary.opacity(0.1))
                                .clipShape(RoundedRectangle(cornerRadius: 12))
                            }
                            .buttonStyle(.plain)
                            .contentShape(RoundedRectangle(cornerRadius: 12))
                            .accessibilityLabel(Text("Mood: \(label)"))
                        }
                    }
                    
                    GroupBox("I want to…") {
                        HStack {
                            AltCommButton(title: "Take a break", symbol: "pause.circle")
                            AltCommButton(title: "Need help", symbol: "questionmark.circle")
                            AltCommButton(title: "Quiet space", symbol: "moon")
                        }
                    }

                    // NEW: Interests selector
                    GroupBox("What are you into lately?") {
                        VStack(alignment: .leading, spacing: 12) {
                            Text("Pick a few interests so we can tailor tips to you.")
                                .font(.footnote)
                                .foregroundStyle(.secondary)
                        }
                        .accessibilityLabel("Interests")
                        .accessibilityHint("Select interests to personalize tips")

                        LazyVGrid(columns: [GridItem(.adaptive(minimum: 110), spacing: 8)], spacing: 8) {
                            ForEach(interestCatalog, id: \.self) { interest in
                                InterestChip(text: interest, isSelected: selectedInterests.contains(interest)) {
                                    if selectedInterests.contains(interest) {
                                        selectedInterests.remove(interest)
                                    } else {
                                        selectedInterests.insert(interest)
                                    }
                                }
                            }
                        }
                    }

                    TextField("Want to share more? (optional)", text: $note, axis: .vertical)
                        .lineLimit(3, reservesSpace: true)
                        .textFieldStyle(.roundedBorder)

                    // Tailored guidance using mood + interests
                    GroupBox("Support Tip") {
                        VStack(alignment: .leading, spacing: 8) {
                            Text(tailoredTip)
                                .font(.callout)
                                .foregroundStyle(.secondary)

                            // NEW: Needs support indicator
                            HStack(spacing: 8) {
                                Image(systemName: needsSupport ? "exclamationmark.triangle.fill" : "checkmark.circle.fill")
                                    .foregroundStyle(needsSupport ? .yellow : .green)
                                Text(needsSupport ? "You might need some extra support today." : "You're doing okay. Small steps help!")
                                    .font(.footnote)
                                    .foregroundStyle(.secondary)
                            }
                        }
                    }

                    // Optional: Suggest a self-care micro-action based on interests
                    if let suggestion = microActionSuggestion {
                        GroupBox("Try This") {
                            Text(suggestion)
                                .font(.callout)
                        }
                    }
                }
                .padding()
                .sensoryFeedback(.success, trigger: showReward)
                .overlay(alignment: .top) {
                    if showReward {
                        RewardBurstView()
                            .transition(.opacity)
                            .onAppear {
                                DispatchQueue.main.asyncAfter(deadline: .now() + 1.0) { showReward = false }
                            }
                    }
                }
            }
            .navigationTitle("EmotiClass")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    Button("Log Check-In") {
                        let entry = CheckInEntry(
                            date: Date(),
                            mood: selectedMood,
                            interests: Array(selectedInterests).sorted(),
                            note: note.trimmingCharacters(in: .whitespacesAndNewlines),
                            needsSupport: needsSupport
                        )
                        store.entries.append(entry)
                        note = ""
                        
                        app.checkInCount += 1
                        let cal = Calendar.current
                        let today = cal.dateComponents([.year, .month, .day], from: Date())
                        if let last = app.lastCheckInDay {
                            if let lastDate = cal.date(from: last), let diff = cal.dateComponents([.day], from: lastDate, to: Date()).day {
                                if diff == 1 {
                                    app.streakDays += 1
                                } else if diff > 1 {
                                    app.streakDays = 1
                                }
                            }
                        } else {
                            app.streakDays = 1
                        }
                        app.lastCheckInDay = today
                        
                        showReward = true
                    }
                    .disabled(selectedMood == nil)
                    .accessibilityHint("Saves your current mood and note for the teacher view")
                }
            }
        }
    }

    // MARK: - Tailored logic
    private var tailoredTip: String {
        let mood = selectedMood
        let interests = selectedInterests

        // Base mood guidance
        let base: String = {
            switch mood {
            case "Happy":
                return "Share your joy! Write a compliment to a classmate today."
            case "Nervous":
                return "Try box breathing: Inhale 4, hold 4, exhale 4, hold 4."
            case "Sad":
                return "It's okay to feel sad. Think of one small thing that went okay today."
            case "Frustrated":
                return "Take a short break and stretch. Then list the next tiny step."
            case "Confident":
                return "Teach someone one thing you learned today to reinforce it."
            case "Curious":
                return "Write one question you want answered by the end of class."
            default:
                return "Pick a mood to get a helpful tip."
            }
        }()

        guard mood != nil, !interests.isEmpty else { return base }

        
        // Layer in interests to personalize the tip
        if interests.contains("Music") {
            return base + " Try a 2-minute playlist that matches your mood."
        }
        if interests.contains("Sports") {
            return base + " Do 10 jumping jacks to reset your energy."
        }
        if interests.contains("Reading") {
            return base + " Read a page from a favorite book to reset."
        }
        if interests.contains("Gaming") {
            return base + " Take a quick strategy pause: what's your next small move?"
        }
        if interests.contains("Art") || interests.contains("Dance") {
            return base + " Doodle or move to a rhythm for one minute."
        }
        if interests.contains("Nature") || interests.contains("Animals") {
            return base + " Think of a calming nature scene or a favorite animal."
        }
        if interests.contains("Coding") || interests.contains("Science") {
            return base + " Turn the problem into steps: input, process, output."
        }
        if interests.contains("Helping Others") {
            return base + " Write one kind message you could send today."
        }
        return base
    }

    // Simple heuristic: flag potential need for support
    private var needsSupport: Bool {
        // Signals: certain moods, long or empty note, no interests selected
        let moodFlag = selectedMood == "Sad" || selectedMood == "Frustrated" || selectedMood == "Nervous"
        let noteFlag = note.trimmingCharacters(in: .whitespacesAndNewlines).count > 120 || note.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
        let interestFlag = selectedInterests.isEmpty
        return moodFlag && (noteFlag || interestFlag)
    }

    // Suggest a micro action based on interests & mood
    private var microActionSuggestion: String? {
        guard let mood = selectedMood else { return nil }
        if selectedInterests.contains("Music") { return "Make a 3-song mood playlist and breathe with the beat." }
        if selectedInterests.contains("Art") { return "Sketch your mood as shapes and colors for 2 minutes." }
        if selectedInterests.contains("Sports") { return "Do a quick stretch flow: neck, shoulders, wrists, ankles." }
        if selectedInterests.contains("Reading") { return "Read a paragraph from something inspiring." }
        if selectedInterests.contains("Gaming") { return "Name the quest: what's the next tiny objective for today?" }
        if selectedInterests.contains("Nature") { return "Look out a window and name 3 things you can see." }
        if selectedInterests.contains("Coding") { return "Break your task into 3 lines of pseudocode." }
        if selectedInterests.contains("Helping Others") { return "Write a kind note for someone who might need it." }
        return mood == "Happy" ? "Pass it on: share a high-five or a compliment." : nil
    }
}

// NEW: Interest chip component
struct InterestChip: View {
    let text: String
    let isSelected: Bool
    let action: () -> Void

    var body: some View {
        Button(action: action) {
            Text(text)
                .font(.caption)
                .padding(.horizontal, 10)
                .padding(.vertical, 8)
                .background(
                    Capsule().fill(isSelected ? Color.accentColor.opacity(0.25) : Color.secondary.opacity(0.12))
                )
                .overlay(
                    Capsule().stroke(isSelected ? Color.accentColor : Color.clear, lineWidth: 1)
                )
        }
        .buttonStyle(.plain)
        .contentShape(Capsule())
        .frame(minHeight: 36)
        .accessibilityLabel(Text("Interest: \(text)"))
        .accessibilityAddTraits(isSelected ? .isSelected : [])
    }
}

struct AltCommButton: View {
    let title: String
    let symbol: String
    var body: some View {
        VStack(spacing: 6) {
            Image(systemName: symbol)
                .font(.title2)
            Text(title)
                .font(.caption)
                .multilineTextAlignment(.center)
        }
        .frame(maxWidth: .infinity)
        .padding(8)
        .background(RoundedRectangle(cornerRadius: 12).fill(Color.secondary.opacity(0.1)))
        .accessibilityLabel(Text(title))
    }
}

// MARK: - CodeQuest (Coding solutions for local community issues prototype)
struct CodeQuestView: View {
    @State private var problemTitle: String = ""
    @State private var description: String = ""
    @State private var ideas: [Idea] = []

    struct Idea: Identifiable, Hashable {
        let id = UUID()
        let title: String
        let detail: String
        let category: String
    }

    let categories = ["Environment", "Safety", "School Life", "Health", "Kindness"]
    @State private var selectedCategory: String = "Environment"

    var body: some View {
        NavigationStack {
            VStack(spacing: 16) {
                TextField("Problem title (e.g., Litter near playground)", text: $problemTitle)
                    .textFieldStyle(.roundedBorder)
                TextField("Describe the problem...", text: $description, axis: .vertical)
                    .lineLimit(3, reservesSpace: true)
                    .textFieldStyle(.roundedBorder)

                Picker("Category", selection: $selectedCategory) {
                    ForEach(categories, id: \.self) { Text($0) }
                }
                .pickerStyle(.segmented)

                Button {
                    let t = problemTitle.trimmingCharacters(in: .whitespacesAndNewlines)
                    let d = description.trimmingCharacters(in: .whitespacesAndNewlines)
                    guard !t.isEmpty, !d.isEmpty else { return }
                    withAnimation { ideas.append(Idea(title: t, detail: d, category: selectedCategory)) }
                    problemTitle = ""
                    description = ""
                } label: {
                    Label("Propose Solution Idea", systemImage: "lightbulb")
                }
                .buttonStyle(.borderedProminent)

                if ideas.isEmpty {
                    ContentUnavailableView("No ideas yet", systemImage: "lightbulb.slash", description: Text("Add your first idea to get started."))
                } else {
                    List {
                        ForEach(ideas) { idea in
                            VStack(alignment: .leading, spacing: 6) {
                                HStack {
                                    Text(idea.title).font(.headline)
                                    Spacer()
                                    TagView(text: idea.category)
                                }
                                Text(idea.detail).font(.subheadline)
                                    .foregroundStyle(.secondary)

                                // Placeholder rubric to encourage practicality & empathy
                                HStack(spacing: 8) {
                                    RubricBadge(text: "Impact")
                                    RubricBadge(text: "Feasible")
                                    RubricBadge(text: "Empathy")
                                }
                            }
                            .padding(.vertical, 6)
                        }
                        .onDelete { offsets in ideas.remove(atOffsets: offsets) }
                    }
                }

                Spacer(minLength: 0)
            }
            .padding()
            .navigationTitle("CodeQuest")
            .toolbar { EditButton() }
        }
    }
}

// Small UI helpers
struct TagView: View {
    let text: String
    var body: some View {
        Text(text)
            .font(.caption)
            .padding(.horizontal, 8)
            .padding(.vertical, 4)
            .background(Capsule().fill(Color.accentColor.opacity(0.15)))
            .accessibilityLabel(Text(text))
    }
}

struct RubricBadge: View {
    let text: String
    var body: some View {
        HStack(spacing: 4) {
            Image(systemName: "checkmark.seal")
            Text(text)
        }
        .font(.caption2)
        .padding(.horizontal, 6)
        .padding(.vertical, 4)
        .background(RoundedRectangle(cornerRadius: 6).fill(Color.secondary.opacity(0.1)))
        .accessibilityLabel(Text(text))
        .accessibilityHint(Text("Rubric tag"))
    }
}

struct RewardBurstView: View {
    @State private var scale: CGFloat = 0.5
    @State private var opacity: Double = 1
    var body: some View {
        ZStack {
            ForEach(0..<12) { i in
                Circle()
                    .fill([.pink, .mint, .yellow, .orange, .blue, .purple].randomElement()!)
                    .frame(width: 10, height: 10)
                    .offset(x: CGFloat.random(in: -80...80), y: CGFloat.random(in: -20...20))
                    .opacity(opacity)
            }
        }
        .scaleEffect(scale)
        .padding(.top, 8)
        .onAppear {
            withAnimation(.easeOut(duration: 0.8)) {
                scale = 1.2
                opacity = 0
            }
        }
        .accessibilityHidden(true)
    }
}

struct CalmCenterView: View {
    @EnvironmentObject private var app: AppState
    @State private var breathePhase: String = "Inhale"
    @State private var seconds: Int = 0
    @State private var isBreathing: Bool = false

    var body: some View {
        NavigationStack {
            VStack(spacing: 20) {
                Toggle(isOn: $app.distractionFreeMode) {
                    Label("Distraction-Free Mode", systemImage: "eye.slash")
                }
                .toggleStyle(.switch)
                .padding()
                .background(RoundedRectangle(cornerRadius: 12).fill(Color.secondary.opacity(0.08)))
                
                HStack(spacing: 12) {
                    NavigationLink(destination: SensorySettingsView()) {
                        Label("Sensory Settings", systemImage: "slider.horizontal.3")
                            .padding(10)
                            .background(RoundedRectangle(cornerRadius: 10).fill(Color.secondary.opacity(0.08)))
                    }
                    NavigationLink(destination: VisualScheduleView()) {
                        Label("Visual Schedule", systemImage: "list.bullet.rectangle.portrait")
                            .padding(10)
                            .background(RoundedRectangle(cornerRadius: 10).fill(Color.secondary.opacity(0.08)))
                    }
                }

                GroupBox("Breathing") {
                    VStack(spacing: 12) {
                        Text(breathePhase)
                            .font(.title2).bold()
                        Text("Box breathing: 4 in • 4 hold • 4 out • 4 hold")
                            .font(.footnote)
                            .foregroundStyle(.secondary)
                        HStack(spacing: 16) {
                            Button(isBreathing ? "Stop" : "Start") { toggleBreathing() }
                                .buttonStyle(.borderedProminent)
                            Text("\(seconds)s")
                                .monospacedDigit()
                                .padding(.horizontal, 8)
                        }
                    }
                }

                GroupBox("Routine") {
                    VStack(alignment: .leading, spacing: 10) {
                        ForEach($app.routineItems) { $item in
                            HStack {
                                Image(systemName: item.completed ? "checkmark.circle.fill" : "circle")
                                    .foregroundStyle(item.completed ? .green : .secondary)
                                Text(item.title)
                                Spacer()
                                Toggle("", isOn: $item.completed)
                                    .labelsHidden()
                            }
                        }
                    }
                }

                GroupBox("Progress") {
                    HStack(spacing: 20) {
                        LabeledContent("Check-Ins") { Text("\(app.checkInCount)") }
                        LabeledContent("Streak") { Text("\(app.streakDays)d") }
                    }
                }

                // Cause-and-effect calming button
                Button {
                    // simple haptic & visual pulse
                    withAnimation(.easeOut(duration: 0.4)) {}
                } label: {
                    Label("Calm Pulse", systemImage: "sparkle")
                        .padding()
                        .frame(maxWidth: .infinity)
                }
                .buttonStyle(.bordered)

                Spacer()
            }
            .padding()
            .navigationTitle("Calm")
        }
    }

    private func toggleBreathing() {
        isBreathing.toggle()
        if isBreathing {
            seconds = 0
            runBreathingCycle()
        }
    }

    private func runBreathingCycle() {
        guard isBreathing else { return }
        let phases = ["Inhale", "Hold", "Exhale", "Hold"]
        var index = 0
        func nextPhase() {
            guard isBreathing else { return }
            breathePhase = phases[index % phases.count]
            index += 1
            DispatchQueue.main.asyncAfter(deadline: .now() + 4) {
                seconds += 4
                nextPhase()
            }
        }
        nextPhase()
    }
}

struct SensorySettingsView: View {
    @EnvironmentObject private var app: AppState
    var body: some View {
        NavigationStack {
            Form {
                Section("Display & Motion") {
                    Toggle("Large Text Mode", isOn: $app.largeTextMode)
                    Toggle("High Contrast", isOn: $app.highContrast)
                    Toggle("Reduce Motion", isOn: $app.reduceMotion)
                }
                Section("Calm") {
                    Toggle("Quiet Mode (dim UI)", isOn: $app.quietMode)
                    Toggle("Distraction-Free Mode", isOn: $app.distractionFreeMode)
                }
            }
            .navigationTitle("Sensory Settings")
        }
    }
}

struct VisualScheduleView: View {
    @State private var items: [String] = ["Check-in", "Breathing", "Class Work", "Break"]
    @State private var firstThen: (String, String) = ("First: Check-in", "Then: Breathing")
    var body: some View {
        NavigationStack {
            VStack(spacing: 16) {
                GroupBox("First / Then") {
                    VStack(alignment: .leading, spacing: 8) {
                        Text(firstThen.0).font(.headline)
                        Text(firstThen.1).font(.headline)
                    }
                }
                GroupBox("Steps Today") {
                    VStack(alignment: .leading, spacing: 8) {
                        ForEach(items, id: \.self) { step in
                            HStack {
                                Image(systemName: "checkmark.seal")
                                Text(step)
                                Spacer()
                            }
                        }
                    }
                }
                Spacer()
            }
            .padding()
            .navigationTitle("Visual Schedule")
        }
    }
}

// MARK: - LearnHub and related views
struct LearnHubView: View {
    @State private var showAskHelp = false

    var body: some View {
        NavigationStack {
            VStack(spacing: 16) {
                // Student quick action button
                Button {
                    showAskHelp = true
                } label: {
                    Label("I'm a Student: Ask for Help", systemImage: "paperplane")
                        .font(.headline)
                        .padding()
                        .frame(maxWidth: .infinity)
                }
                .buttonStyle(.borderedProminent)
                .accessibilityLabel("Ask for Help")

                GroupBox("Tools") {
                    VStack(alignment: .leading, spacing: 12) {
                        NavigationLink(destination: AskForHelpView()) { Label("Ask for Help", systemImage: "envelope") }
                        NavigationLink(destination: AIStudyAssistantView()) { Label("AI Study Assistant", systemImage: "wand.and.stars") }
                        NavigationLink(destination: StudyBuddiesView()) { Label("Study Buddies", systemImage: "person.3") }
                    }
                }

                GroupBox("Share") {
                    VStack(alignment: .leading, spacing: 12) {
                        // Replace this URL with your real website/TestFlight/App Store link
                        let projectURL = URL(string: "https://example.com/my-project")!

                        Link(destination: projectURL) {
                            Label("Open Project Page", systemImage: "link")
                        }

                        ShareLink(item: projectURL) {
                            Label("Share Project", systemImage: "square.and.arrow.up")
                        }
                    }
                }

                Spacer()
            }
            .padding()
            .navigationTitle("Learn")
            .navigationDestination(isPresented: $showAskHelp) { AskForHelpView() }
        }
    }
}

struct AskForHelpView: View {
    @State private var subject: String = ""
    @State private var messageBody: String = ""
    @State private var recipient: String = "Teacher"
    @State private var sentMessages: [HelpMessage] = []
    @State private var showSent: Bool = false

    var body: some View {
        Form {
            Section("Recipient") {
                Picker("To", selection: $recipient) {
                    Text("Teacher").tag("Teacher")
                    Text("Counselor").tag("Counselor")
                }
                .pickerStyle(.segmented)
            }
            Section("Subject") {
                TextField("Math homework help", text: $subject)
            }
            Section("Message") {
                TextEditor(text: $messageBody)
                    .frame(minHeight: 120)
            }
            Section {
                Button {
                    let s = subject.trimmingCharacters(in: .whitespacesAndNewlines)
                    let b = messageBody.trimmingCharacters(in: .whitespacesAndNewlines)
                    guard !s.isEmpty, !b.isEmpty else { return }
                    let msg = HelpMessage(date: Date(), subject: s, body: b, recipient: recipient)
                    sentMessages.insert(msg, at: 0)
                    subject = ""; messageBody = ""; showSent = true
                } label: {
                    Label("Send Privately", systemImage: "paperplane.fill")
                }
                .buttonStyle(.borderedProminent)
            }

            if !sentMessages.isEmpty {
                Section("Sent (Local)") {
                    ForEach(sentMessages) { msg in
                        VStack(alignment: .leading, spacing: 4) {
                            Text(msg.subject).font(.headline)
                            Text("To: \(msg.recipient)").font(.caption)
                            Text(msg.body).font(.subheadline)
                                .foregroundStyle(.secondary)
                        }
                    }
                }
            }
        }
        .navigationTitle("Ask for Help")
        .alert("Sent!", isPresented: $showSent) { Button("OK", role: .cancel) {} }
    }
}

struct AIStudyAssistantView: View {
    @State private var problem: String = ""
    @State private var steps: [String] = []

    var body: some View {
        VStack(spacing: 12) {
            TextField("Paste your problem (e.g., Solve: 2x + 3 = 11)", text: $problem, axis: .vertical)
                .textFieldStyle(.roundedBorder)
                .lineLimit(3, reservesSpace: true)
            Button {
                steps = solveSteps(for: problem)
            } label: {
                Label("Explain Step-by-Step", systemImage: "wand.and.stars")
            }
            .buttonStyle(.borderedProminent)

            if steps.isEmpty {
                ContentUnavailableView("No explanation yet", systemImage: "text.badge.questionmark", description: Text("Enter a problem to see steps."))
            } else {
                List(steps, id: \.self) { Text($0) }
            }
            Spacer()
        }
        .padding()
        .navigationTitle("AI Study Assistant")
    }

    private func solveSteps(for text: String) -> [String] {
        let t = text.lowercased()
        // Very simple prototype rules. Replace with on-device AI later.
        if t.contains("2x + 3 = 11") || t.contains("2x+3=11") {
            return [
                "Start with 2x + 3 = 11",
                "Subtract 3 from both sides: 2x = 8",
                "Divide both sides by 2: x = 4",
                "Answer: x = 4"
            ]
        }
        if t.contains("photosynthesis") {
            return [
                "Plants use sunlight to make food.",
                "They take in carbon dioxide and water.",
                "In chloroplasts, they produce glucose and oxygen.",
                "Sunlight + CO₂ + H₂O → Glucose + O₂"
            ]
        }
        return [
            "1. Read the problem carefully and identify what is asked.",
            "2. List the knowns and unknowns.",
            "3. Choose a method (algebra, diagram, definition, etc.).",
            "4. Solve step-by-step, checking each step.",
            "5. Verify the answer makes sense."
        ]
    }
}

struct StudyBuddiesView: View {
    @State private var myName: String = ""
    @State private var mySubjects: Set<String> = []
    @State private var myInterests: Set<String> = []

    private let subjects = ["Math", "Science", "History", "ELA", "Art", "Coding"]
    private let interests = ["Robotics", "Music", "Sports", "Reading", "Games", "Nature"]

    @State private var buddies: [StudyBuddy] = [
        StudyBuddy(name: "Alex", subjects: ["Math", "Science"], interests: ["Robotics", "Games"]),
        StudyBuddy(name: "Sam", subjects: ["ELA", "History"], interests: ["Reading", "Music"]),
        StudyBuddy(name: "Riley", subjects: ["Math", "Coding"], interests: ["Games", "Robotics"])
    ]

    var matches: [StudyBuddy] {
        buddies.filter { buddy in
            !(Set(buddy.subjects).intersection(mySubjects).isEmpty) || !(Set(buddy.interests).intersection(myInterests).isEmpty)
        }
    }

    var body: some View {
        NavigationStack {
            ScrollView {
                VStack(alignment: .leading, spacing: 16) {
                    GroupBox("About You") {
                        VStack(alignment: .leading, spacing: 12) {
                            TextField("Your name", text: $myName)
                                .textFieldStyle(.roundedBorder)
                            Text("Subjects")
                            WrapChips(options: subjects, selection: $mySubjects)
                            Text("Interests")
                            WrapChips(options: interests, selection: $myInterests)
                        }
                    }

                    GroupBox("Matches") {
                        if matches.isEmpty {
                            ContentUnavailableView("No matches yet", systemImage: "person.crop.circle.badge.questionmark", description: Text("Pick subjects or interests to find buddies."))
                        } else {
                            VStack(alignment: .leading, spacing: 10) {
                                ForEach(matches) { buddy in
                                    HStack {
                                        Image(systemName: "person.circle")
                                        VStack(alignment: .leading) {
                                            Text(buddy.name).font(.headline)
                                            Text("Subjects: \(buddy.subjects.joined(separator: ", "))")
                                                .font(.caption)
                                                .foregroundStyle(.secondary)
                                        }
                                        Spacer()
                                        Button("Invite") {}
                                            .buttonStyle(.bordered)
                                    }
                                }
                            }
                        }
                    }
                }
                .padding()
            }
            .navigationTitle("Study Buddies")
        }
    }
}

struct WrapChips: View {
    let options: [String]
    @Binding var selection: Set<String>
    var body: some View {
        LazyVGrid(columns: [GridItem(.adaptive(minimum: 110), spacing: 8)], spacing: 8) {
            ForEach(options, id: \.self) { option in
                let selected = selection.contains(option)
                Button {
                    if selected { selection.remove(option) } else { selection.insert(option) }
                } label: {
                    Text(option)
                        .font(.caption)
                        .padding(.horizontal, 10)
                        .padding(.vertical, 8)
                        .background(Capsule().fill(selected ? Color.accentColor.opacity(0.25) : Color.secondary.opacity(0.12)))
                        .overlay(Capsule().stroke(selected ? Color.accentColor : Color.clear, lineWidth: 1))
                }
                .buttonStyle(.plain)
            }
        }
    }
}

// MARK: - Teacher Dashboard (Spreadsheet-like view)
struct TeacherDashboardView: View {
    @EnvironmentObject private var store: CheckInStore
    @EnvironmentObject private var app: AppState
    @State private var showShare: Bool = false
    @State private var csvURL: URL? = nil

    var body: some View {
        NavigationStack {
            VStack(spacing: 0) {
                if store.entries.isEmpty {
                    ContentUnavailableView("No check-ins yet", systemImage: "tablecells.badge.ellipsis", description: Text("When students log a check-in, it will appear here."))
                        .padding()
                } else {
                    // Header row
                    ScrollView([.vertical, .horizontal]) {
                        VStack(alignment: .leading, spacing: 0) {
                            RowView(cells: headerCells, isHeader: true)
                            ForEach(store.entries.sorted { $0.date > $1.date }) { entry in
                                RowView(cells: rowCells(for: entry), isHeader: false)
                            }
                        }
                        .padding(.horizontal)
                        .padding(.vertical, 8)
                        .accessibilityElement(children: .contain)
                        .accessibilityLabel("Teacher dashboard table")
                    }
                }
            }
            .navigationTitle("Teacher")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    Button {
                        exportCSV()
                    } label: {
                        Label("Export CSV", systemImage: "square.and.arrow.up")
                    }
                    .disabled(store.entries.isEmpty)
                    .accessibilityHint("Share a CSV file of check-ins")
                }
            }
            .sheet(isPresented: $showShare, onDismiss: {
                csvURL = nil
            }) {
                if let csvURL = csvURL {
                    ShareLink(item: csvURL, preview: SharePreview("EmotiClass Check-Ins", image: Image(systemName: "tablecells")))
                }
            }
        }
    }

    private var headerCells: [String] { ["Date", "Mood", "Interests", "Note", "Needs Support"] }

    private func rowCells(for entry: CheckInEntry) -> [String] {
        let df = DateFormatter()
        df.dateStyle = .short
        df.timeStyle = .short
        let dateStr = df.string(from: entry.date)
        let moodStr = entry.mood ?? "—"
        let interestsStr = entry.interests.joined(separator: ", ")
        let noteStr = entry.note.replacingOccurrences(of: "\n", with: " ")
        let supportStr = entry.needsSupport ? "Yes" : "No"
        return [dateStr, moodStr, interestsStr, noteStr, supportStr]
    }

    // Generate and share CSV
    private func exportCSV() {
        let header = headerCells.joined(separator: ",")
        let rows = store.entries.sorted { $0.date > $1.date }.map { entry in
            let cells = rowCells(for: entry).map { csvEscape($0) }
            return cells.joined(separator: ",")
        }
        let csv = ([header] + rows).joined(separator: "\n")
        do {
            let url = FileManager.default.temporaryDirectory.appendingPathComponent("EmotiClass_CheckIns.csv")
            try csv.data(using: .utf8)?.write(to: url)
            self.csvURL = url
            self.showShare = true
        } catch {
            print("CSV export failed: \(error)")
        }
    }

    private func csvEscape(_ field: String) -> String {
        var f = field
        if f.contains("\"") { f = f.replacingOccurrences(of: "\"", with: "\"\"") }
        if f.contains(",") || f.contains("\n") || f.contains("\"") { f = "\"" + f + "\"" }
        return f
    }
}

// Simple row view to emulate a spreadsheet
private struct RowView: View {
    let cells: [String]
    let isHeader: Bool

    var body: some View {
        HStack(alignment: .top, spacing: 12) {
            ForEach(cells, id: \.self) { text in
                Text(text)
                    .font(isHeader ? .headline : .footnote)
                    .frame(minWidth: 140, alignment: .leading)
                    .padding(.vertical, 8)
            }
        }
        .frame(maxWidth: .infinity, alignment: .leading)
        .background(isHeader ? Color.secondary.opacity(0.08) : Color.clear)
        .overlay(Rectangle().fill(Color.secondary.opacity(0.1)).frame(height: 1), alignment: .bottom)
        .accessibilityElement(children: .contain)
    }
}

#Preview {
    ContentView()
        .environmentObject(CheckInStore.shared)
        .environmentObject(AppState.shared)
}


git add codemagic.yaml 
name: multiedit_pro
description: Editor completo de Foto, Vídeo e Voz — tudo em um só lugar.
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.1
  image_picker: ^1.0.7
  image: ^4.1.3
  video_player: ^2.8.2
  ffmpeg_kit_flutter: ^6.0.3
  audioplayers: ^5.2.1
  record: ^5.0.4
  flutter_sound: ^9.2.13
  flutter_tts: ^3.8.5
  path_provider: ^2.1.1
  shared_preferences: ^2.2.2
  share_plus: ^7.2.1
  permission_handler: ^11.1.0
  sqflite: ^2.3.0
  path: ^1.8.3
  google_mobile_ads: ^5.1.0
  in_app_purchase: ^3.1.13

dev_dependencies:
  flutter_test: ^1.1.0
  flutter_lints: ^3.0.1

flutter:
  uses-material-design: true
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'screens/home_screen.dart';
import 'services/app_state.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => AppState(),
      child: const MultiEditApp(),
    ),
  );
}

class MultiEditApp extends StatelessWidget {
  const MultiEditApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'MultiEdit Pro',
      theme: ThemeData(
        primarySwatch: Colors.blue,
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.blueAccent),
        useMaterial3: true,
        fontFamily: 'Roboto',
      ),
      home: const HomeScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}
class ProjectModel {
  final int? id;
  final String name;
  final String type;
  final String filePath;
  final String? thumbnailPath;
  final Map<String, dynamic>? edits;
  final DateTime createdAt;
  final DateTime updatedAt;

  ProjectModel({
    this.id,
    required this.name,
    required this.type,
    required this.filePath,
    this.thumbnailPath,
    this.edits,
    required this.createdAt,
    required this.updatedAt,
  });

  Map<String, dynamic> toMap() {
    return {
      'id': id,
      'name': name,
      'type': type,
      'filePath': filePath,
      'thumbnailPath': thumbnailPath,
      'edits': edits != null ? _mapToString(edits!) : null,
      'createdAt': createdAt.toIso8601String(),
      'updatedAt': updatedAt.toIso8601String(),
    };
  }

  factory ProjectModel.fromMap(Map<String, dynamic> map) {
    return ProjectModel(
      id: map['id'] as int?,
      name: map['name'] as String,
      type: map['type'] as String,
      filePath: map['filePath'] as String,
      thumbnailPath: map['thumbnailPath'] as String?,
      edits: map['edits'] != null ? _stringToMap(map['edits'] as String) : null,
      createdAt: DateTime.parse(map['createdAt'] as String),
      updatedAt: DateTime.parse(map['updatedAt'] as String),
    );
  }

  static String _mapToString(Map<String, dynamic> map) {
    return map.entries.map((e) => '${e.key}:${e.value}').join('|');
  }

  static Map<String, dynamic> _stringToMap(String str) {
    final Map<String, dynamic> result = {};
    for (final pair in str.split('|')) {
      final parts = pair.split(':');
      if (parts.length >= 2) {
        final key = parts[0];
        final value = parts.sublist(1).join(':');
        result[key] = double.tryParse(value) ?? value;
      }
    }
    return result;
  }
}
import 'package:flutter/foundation.dart';

class AppState extends ChangeNotifier {
  bool _isPremium = false;
  bool get isPremium => _isPremium;

  void setPremium(bool value) {
    _isPremium = value;
    notifyListeners();
  }
}

import 'dart:io';
import 'package:ffmpeg_kit_flutter/ffmpeg_kit.dart';
import 'package:ffmpeg_kit_flutter/return_code.dart';
import 'package:path_provider/path_provider.dart';

class AudioProcessor {
  final List<Map<String, dynamic>> voiceEffects = [
    {'id': 'normal', 'name': 'Normal', 'filter': null},
    {'id': 'robot', 'name': 'Robô', 'filter': 'afftdn=nf=-30, asetrate=44100*0.8,atempo=1.25'},
    {'id': 'baby', 'name': 'Bebê', 'filter': 'asetrate=44100*1.5,atempo=0.66'},
    {'id': 'deep', 'name': 'Grave', 'filter': 'asetrate=44100*0.7,atempo=1.43'},
    {'id': 'high', 'name': 'Agudo', 'filter': 'asetrate=44100*1.4,atempo=0.71'},
    {'id': 'echo', 'name': 'Eco', 'filter': 'aecho=0.8:0.88:60:0.4'},
    {'id': 'radio', 'name': 'Rádio', 'filter': 'afftdn=nf=-20, equalizer=f=2000:t=q:w=1:g=6, equalizer=f=400:t=q:w=1:g=-4, acompressor'},
    {'id': 'underwater', 'name': 'Subaquático', 'filter': 'aecho=0.6:0.9:1000:0.6, lowpass=f=800'},
    {'id': 'demon', 'name': 'Demônio', 'filter': 'asetrate=44100*0.6,atempo=1.6,aecho=0.7:0.9:300:0.5'},
    {'id': 'chipmunk', 'name': 'Esquilo', 'filter': 'asetrate=44100*1.8,atempo=0.55'},
  ];

  Future<String> applyEffect(String inputPath, String effectId) async {
    final effect = voiceEffects.firstWhere((e) => e['id'] == effectId);
    if (effect['filter'] == null) return inputPath;

    final tempDir = await getTemporaryDirectory();
    final outputPath = '${tempDir.path}/effect_${effectId}_${DateTime.now().millisecondsSinceEpoch}.m4a';

    final command = '-i "$inputPath" -af "${effect['filter']}" -c:a aac "$outputPath"';

    final session = await FFmpegKit.execute(command);
    final returnCode = await session.getReturnCode();

    if (ReturnCode.isSuccess(returnCode)) {
      return outputPath;
    } else {
      throw Exception('Erro ao aplicar efeito');
    }
  }

  Future<String> changeSpeed(String inputPath, double speed) async {
    final tempDir = await getTemporaryDirectory();
    final outputPath = '${tempDir.path}/speed_${speed}_${DateTime.now().millisecondsSinceEpoch}.m4a';
    final command = '-i "$inputPath" -filter:a "atempo=$speed" "$outputPath"';
    final session = await FFmpegKit.execute(command);
    final returnCode = await session.getReturnCode();
    if (ReturnCode.isSuccess(returnCode)) return outputPath;
    else throw Exception('Erro ao alterar velocidade');
  }

  Future<String> extractAudioFromVideo(String videoPath) async {
    final tempDir = await getTemporaryDirectory();
    final outputPath = '${tempDir.path}/extracted_audio_${DateTime.now().millisecondsSinceEpoch}.m4a';
    final command = '-i "$videoPath" -q:a 0 -map a "$outputPath"';
    final session = await FFmpegKit.execute(command);
    final returnCode = await session.getReturnCode();
    if (ReturnCode.isSuccess(returnCode)) return outputPath;
    else throw Exception('Erro ao extrair áudio');
  }
}
import 'dart:io';
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';
import '../models/project_model.dart';

class DatabaseService {
  static final DatabaseService instance = DatabaseService._init();
  static Database? _database;

  DatabaseService._init();

  Future<Database> get database async {
    if (_database != null) return _database!;
    _database = await _initDB('multiedit_pro.db');
    return _database!;
  }

  Future<Database> _initDB(String fileName) async {
    final dbPath = await getDatabasesPath();
    final path = join(dbPath, fileName);
    return await openDatabase(path, version: 1, onCreate: _createDB);
  }

  Future _createDB(Database db, int version) async {
    await db.execute('''
      CREATE TABLE projects (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        type TEXT NOT NULL,
        filePath TEXT NOT NULL,
        thumbnailPath TEXT,
        edits TEXT,
        createdAt TEXT NOT NULL,
        updatedAt TEXT NOT NULL
      )
    ''');
  }

  Future<ProjectModel> createProject(ProjectModel project) async {
    final db = await instance.database;
    final id = await db.insert('projects', project.toMap());
    return ProjectModel(
      id: id, name: project.name, type: project.type,
      filePath: project.filePath, thumbnailPath: project.thumbnailPath,
      edits: project.edits, createdAt: project.createdAt, updatedAt: project.updatedAt,
    );
  }

  Future<List<ProjectModel>> getAllProjects() async {
    final db = await instance.database;
    final result = await db.query('projects', orderBy: 'updatedAt DESC');
    return result.map((json) => ProjectModel.fromMap(json)).toList();
  }

  Future<int> deleteProjectWithFiles(ProjectModel project) async {
    final db = await instance.database;
    if (await File(project.filePath).exists()) await File(project.filePath).delete();
    if (project.thumbnailPath != null && await File(project.thumbnailPath!).exists()) {
      await File(project.thumbnailPath!).delete();
    }
    return await db.delete('projects', where: 'id = ?', whereArgs: [project.id]);
  }
}
import 'package:flutter/material.dart';
import 'photo_editor.dart';
import 'video_editor.dart';
import 'voice_editor.dart';
import 'projects_screen.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('📱 MultiEdit Pro'), centerTitle: true),
      body: Container(
        decoration: const BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topCenter, end: Alignment.bottomCenter,
            colors: [Color(0xFFE3F2FD), Color(0xFFBBDEFB)],
          ),
        ),
        child: Padding(
          padding: const EdgeInsets.all(20),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              const SizedBox(height: 20),
              const Text('Olá! O que você quer editar hoje?',
                  style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold), textAlign: TextAlign.center),
              const SizedBox(height: 40),
              _buildOptionCard(context, Icons.photo_library, 'Editar Foto', Colors.purple,
                  () => Navigator.push(context, MaterialPageRoute(builder: (_) => const PhotoEditor()))),
              const SizedBox(height: 20),
              _buildOptionCard(context, Icons.video_library, 'Editar Vídeo', Colors.redAccent,
                  () => Navigator.push(context, MaterialPageRoute(builder: (_) => const VideoEditor()))),
              const SizedBox(height: 20),
              _buildOptionCard(context, Icons.mic, 'Modificar Voz', Colors.green,
                  () => Navigator.push(context, MaterialPageRoute(builder: (_) => const VoiceEditor()))),
              const SizedBox(height: 20),
              _buildOptionCard(context, Icons.folder, 'Meus Projetos', Colors.orange,
                  () => Navigator.push(context, MaterialPageRoute(builder: (_) => const ProjectsScreen()))),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildOptionCard(BuildContext context, IconData icon, String title, Color color, VoidCallback onTap) {
    return Card(
      elevation: 5, shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),
      child: InkWell(
        onTap: onTap, borderRadius: BorderRadius.circular(16),
        child: Padding(
          padding: const EdgeInsets.all(25),
          child: Row(
            children: [
              Container(padding: const EdgeInsets.all(15), decoration: BoxDecoration(
                  color: color.withOpacity(0.15), borderRadius: BorderRadius.circular(12)),
                  child: Icon(icon, size: 35, color: color)),
              const SizedBox(width: 20),
              Text(title, style: const TextStyle(fontSize: 18, fontWeight: FontWeight.w600)),
            ],
          ),
        ),
      ),
    );
  }
}
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import 'package:image/image.dart' as img;
import 'package:path_provider/path_provider.dart';
import 'package:share_plus/share_plus.dart';
import '../../models/project_model.dart';
import '../../services/database_service.dart';

class PhotoEditor extends StatefulWidget {
  final ProjectModel? project;
  const PhotoEditor({super.key, this.project});

  @override
  State<PhotoEditor> createState() => _PhotoEditorState();
}

class _PhotoEditorState extends State<PhotoEditor> {
  File? _imageFile;
  double _brightness = 1.0, _contrast = 1.0, _saturation = 1.0;
  final ImagePicker _picker = ImagePicker();

  @override
  void initState() {
    super.initState();
    if (widget.project != null) {
      _imageFile = File(widget.project!.filePath);
      if (widget.project!.edits != null) {
        _brightness = widget.project!.edits!['brightness'] ?? 1.0;
        _contrast = widget.project!.edits!['contrast'] ?? 1.0;
        _saturation = widget.project!.edits!['saturation'] ?? 1.0;
      }
    }
  }

  Future<void> _pickImage() async {
    final XFile? picked = await _picker.pickImage(source: ImageSource.gallery);
    if (picked != null) setState(() => _imageFile = File(picked.path));
  }

  Future<File> _applyAdjustments() async {
    final original = img.decodeImage(await _imageFile!.readAsBytes())!;
    final adjusted = img.adjustColor(original, brightness: _brightness, contrast: _contrast, saturation: _saturation);
    final tempDir = await getTemporaryDirectory();
    final output = File('${tempDir.path}/edited_photo.jpg');
    await output.writeAsBytes(img.encodeJpg(adjusted));
    return output;
  }

  Future<void> _saveProject() async {
    if (_imageFile == null) return;
    final nameController = TextEditingController(text: widget.project?.name ?? 'Projeto Foto ${DateTime.now().day}/${DateTime.now().month}');
    final confirm = await showDialog<bool>(context: context,
      builder: (context) => AlertDialog(title: const Text('Salvar Projeto'),
        content: TextField(controller: nameController, decoration: const InputDecoration(labelText: 'Nome do projeto')),
        actions: [TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Cancelar')),
          TextButton(onPressed: () => Navigator.pop(context, true), child: const Text('Salvar'))],
      ),
    );
    if (confirm == true) {
      final now = DateTime.now();
      final project = ProjectModel(
        name: nameController.text, type: 'photo', filePath: _imageFile!.path,
        edits: {'brightness': _brightness, 'contrast': _contrast, 'saturation': _saturation},
        createdAt: widget.project?.createdAt ?? now, updatedAt: now,
      );
      widget.project == null
          ? await DatabaseService.instance.createProject(project)
          : await DatabaseService.instance.updateProject(project);
      if (mounted) ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('✅ Projeto salvo!')));
    }
  }

  Future<void> _exportImage() async {
    final edited = await _applyAdjustments();
    Share.shareXFiles([XFile(edited.path)], text: 'Foto editada com MultiEdit Pro!');
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('📸 Editor de Fotos'),
        actions: [if (_imageFile != null) IconButton(icon: const Icon(Icons.save), onPressed: _saveProject)],
      ),
      body: Column(children: [
        Expanded(child: _imageFile == null
            ? const Center(child: Text('Selecione uma imagem para começar', style: TextStyle(fontSize: 16)))
            : Image.file(_imageFile!, fit: BoxFit.contain)),
        if (_imageFile != null) ...[
          Padding(padding: const EdgeInsets.all(15), child: Column(children: [
            _buildSlider('Brilho', _brightness, (v) => setState(() => _brightness = v)),
            _buildSlider('Contraste', _contrast, (v) => setState(() => _contrast = v)),
            _buildSlider('Saturação', _saturation, (v) => setState(() => _saturation = v)),
          ])),
          Padding(padding: const EdgeInsets.symmetric(horizontal: 15, vertical: 10),
            child: ElevatedButton.icon(onPressed: _exportImage, icon: const Icon(Icons.save_alt),
              label: const Text('Salvar e Compartilhar', style: TextStyle(fontSize: 16)),
              style: ElevatedButton.styleFrom(minimumSize: const Size(double.infinity, 50)),
            ),
          ),
        ],
      ]),
      floatingActionButton: FloatingActionButton(onPressed: _pickImage, child: const Icon(Icons.add_photo_alternate, size: 28)),
    );
  }

  Widget _buildSlider(String label, double value, ValueChanged<double> onChanged) {
    return Column(children: [
      Row(mainAxisAlignment: MainAxisAlignment.spaceBetween, children: [Text(label), Text(value.toStringAsFixed(2))]),
      Slider(value: value, min: 0.0, max: 2.0, onChanged: onChanged),
    ]);
  }
}
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import 'package:video_player/video_player.dart';
import 'package:share_plus/share_plus.dart';
import '../../models/project_model.dart';
import '../../services/database_service.dart';
import '../../services/video_processor.dart';

class VideoEditor extends StatefulWidget {
  final ProjectModel? project;
  const VideoEditor({super.key, this.project});

  @override
  State<VideoEditor> createState() => _VideoEditorState();
}

class _VideoEditorState extends State<VideoEditor> {
  XFile? _videoFile;
  VideoPlayerController? _controller;
  final ImagePicker _picker = ImagePicker();
  final VideoProcessor _videoProcessor = VideoProcessor();
  bool _isProcessing = false;
  double _startTime = 0, _endTime = 0, _videoSpeed = 1.0;
  String _selectedResolution = '720p';
  final List<String> _resolutions = ['480p', '720p', '1080p', '4K'];

  @override
  void initState() {
    super.initState();
    if (widget.project != null) {
      _videoFile = XFile(widget.project!.filePath);
      _initController();
    }
  }

  Future<void> _initController() async {
    _controller = VideoPlayerController.file(File(_videoFile!.path))
      ..initialize().then((_) {
        _endTime = _controller!.value.duration.inSeconds.toDouble();
        setState(() {});
      });
  }

  Future<void> _pickVideo() async {
    final XFile? picked = await _picker.pickVideo(source: ImageSource.gallery);
    if (picked != null) {
      setState(() { _videoFile = picked; _isProcessing = true; });
      _controller = VideoPlayerController.file(File(picked.path))
        ..initialize().then((_) {
          _endTime = _controller!.value.duration.inSeconds.toDouble();
          setState(() => _isProcessing = false);
        });
    }
  }

  Future<void> _trimVideo() async {
    if (_videoFile == null) return;
    setState(() => _isProcessing = true);
    try {
      final result = await _videoProcessor.trimVideo(_videoFile!.path, _startTime, _endTime);
      setState(() => _videoFile = XFile(result));
      await _initController();
      if (mounted) ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('✅ Vídeo cortado!')));
    } catch (e) {
      if (mounted) ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro: $e')));
    } finally { setState(() => _isProcessing = false); }
  }

  Future<void> _exportVideo() async {
    if (_videoFile == null) return;
    setState(() => _isProcessing = true);
    try {
      final tempDir = await getTemporaryDirectory();
      final outputPath = '${tempDir.path}/MultiEditPro_${DateTime.now().millisecondsSinceEpoch}.mp4';
      await _videoProcessor.exportVideo(_videoFile!.path, outputPath, _selectedResolution);
      await Share.shareXFiles([XFile(outputPath)], text: 'Vídeo editado com MultiEdit Pro!');
    } catch (e) {
      if (mounted) ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro: $e')));
    } finally { setState(() => _isProcessing = false); }
  }

  Future<void> _saveProject() async {
    if (_videoFile == null) return;
    final nameController = TextEditingController(text: widget.project?.name ?? 'Projeto Vídeo');
    final confirm = await showDialog<bool>(context: context,
      builder: (context) => AlertDialog(title: const Text('Salvar Projeto'),
        content: TextField(controller: nameController, decoration: const InputDecoration(labelText: 'Nome')),
        actions: [TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Cancelar')),
          TextButton(onPressed: () => Navigator.pop(context, true), child: const Text('Salvar'))],
      ),
    );
    if (confirm == true) {
      final now = DateTime.now();
      final project = ProjectModel(
        name: nameController.text, type: 'video', filePath: _videoFile!.path,
        createdAt: widget.project?.createdAt ?? now, updatedAt: now,
      );
      widget.project == null
          ? await DatabaseService.instance.createProject(project)
          : await DatabaseService.instance.updateProject(project);
      if (mounted) ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('✅ Projeto salvo!')));
    }
  }

  @override
  void dispose() { _controller?.dispose(); super.dispose(); }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('🎬 Editor de Vídeo'),
        actions: [if (_videoFile != null) IconButton(icon: const Icon(Icons.save), onPressed: _saveProject)],
      ),
      body: _isProcessing
          ? const Center(child: Column(mainAxisAlignment: MainAxisAlignment.center,
              children: [CircularProgressIndicator(), SizedBox(height: 15), Text('Processando vídeo...')]))
          : Column(children: [
              Expanded(child: _videoFile == null || _controller == null || !_controller!.value.isInitialized
                  ? const Center(child: Text('Selecione um vídeo para começar', style: TextStyle(fontSize: 16)))
                  : AspectRatio(aspectRatio: _controller!.value.aspectRatio,
                      child: Stack(alignment: Alignment.bottomCenter, children: [
                        VideoPlayer(_controller!),
                        VideoProgressIndicator(_controller!.value, allowScrubbing: true),
                      ]),
                    ),
              ),
              if (_videoFile != null) Padding(padding: const EdgeInsets.all(15), child: Column(children: [
                Row(mainAxisAlignment: MainAxisAlignment.center, children: [
                  IconButton(icon: Icon(_controller?.value.isPlaying ?? false ? Icons.pause : Icons.play_arrow, size: 32),
                    onPressed: () => setState(() => _controller!.value.isPlaying ? _controller!.pause() : _controller!.play()),
                  ),
                ]),
                const Divider(), const Text('✂️ Cortar Vídeo', style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
                Row(children: [
                  Expanded(child: Column(children: [const Text('Início'), Slider(value: _startTime, min: 0, max: _endTime, onChanged: (v) => setState(() => _startTime = v))])),
                  Expanded(child: Column(children: [const Text('Fim'), Slider(value: _endTime, min: _startTime, max: _controller?.value.duration.inSeconds.toDouble() ?? 60, onChanged: (v) => setState(() => _endTime = v))])),
                ]),
                ElevatedButton.icon(onPressed: _trimVideo, icon: const Icon(Icons.cut), label: const Text('Aplicar Corte'),
                  style: ElevatedButton.styleFrom(minimumSize: const Size(double.infinity, 45)),
                ),
                const SizedBox(height: 10),
                Row(children: [const Text('📺 Resolução:'), const SizedBox(width: 15),
                  DropdownButton<String>(value: _selectedResolution,
                    items: _resolutions.map((r) => DropdownMenuItem(value: r, child: Text(r))).toList(),
                    onChanged: (v) => setState(() => _selectedResolution = v!),
                  ),
                ]),
                const SizedBox(height: 10),
                ElevatedButton.icon(onPressed: _exportVideo, icon: const Icon(Icons.save_alt), label: const Text('Exportar Vídeo'),
                  style: ElevatedButton.styleFrom(minimumSize: const Size(double.infinity, 45)),
                ),
              ])),
            ]),
      floatingActionButton: FloatingActionButton(onPressed: _pickVideo, child: const Icon(Icons.video_collection, size: 28)),
    );
  }
}
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:record/record.dart';
import 'package:audioplayers/audioplayers.dart';
import 'package:flutter_tts/flutter_tts.dart';
import 'package:image_picker/image_picker.dart';
import 'package:share_plus/share_plus.dart';
import '../../models/project_model.dart';
import '../../services/database_service.dart';
import '../../services/audio_processor.dart';

class VoiceEditor extends StatefulWidget {
  final ProjectModel? project;
  const VoiceEditor({super.key, this.project});

  @override
  State<VoiceEditor> createState() => _VoiceEditorState();
}

class _VoiceEditorState extends State<VoiceEditor> {
  final AudioRecorder _recorder = AudioRecorder();
  final AudioPlayer _player = AudioPlayer();
  final FlutterTts _tts = FlutterTts();
  final AudioProcessor _audioProcessor = AudioProcessor();
  final ImagePicker _picker = ImagePicker();
  bool _isRecording = false, _isProcessing = false;
  String? _originalAudioPath, _processedAudioPath;
  String _selectedEffect = 'normal';
  double _speed = 1.0;

  @override
  void initState() {
    super.initState();
    _tts.setLanguage('pt-BR');
    if (widget.project != null) {
      _originalAudioPath = widget.project!.filePath;
    }
  }

  Future<void> _toggleRecording() async {
    if (await _recorder.hasPermission()) {
      if (_isRecording) {
        _originalAudioPath = await _recorder.stop();
        setState(() => _isRecording = false);
        _applySelectedEffect();
      } else {
        final tempDir = await Directory.systemTemp;
        await _recorder.start(const RecordConfig(encoder: AudioEncoder.aacLc),
            path: '${tempDir.path}/recording_${DateTime.now().millisecondsSinceEpoch}.m4a');
        setState(() => _isRecording = true);
      }
    }
  }

  Future<void> _importAudio() async {
    final XFile? picked = await _picker.pickVideo(source: ImageSource.gallery);
    if (picked != null) {
      setState(() => _isProcessing = true);
      try {
        _originalAudioPath = await _audioProcessor.extractAudioFromVideo(picked.path);
        await _applySelectedEffect();
      } catch (e) {
        if (mounted) ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro: $e')));
      } finally { setState(() => _isProcessing = false); }
    }
  }

  Future<void> _applySelectedEffect() async {
    if (_originalAudioPath == null) return;
    setState(() => _isProcessing = true);
    try {
      _processedAudioPath = await _audioProcessor.applyEffect(_originalAudioPath!, _selectedEffect);
      if (_speed != 1.0) _processedAudioPath = await _audioProcessor.changeSpeed(_processedAudioPath!, _speed);
      setState(() {});
    } catch (e) {
      if (mounted) ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro: $e')));
    } finally { setState(() => _isProcessing = false); }
  }

  Future<void> _playAudio() async {
    final path = _processedAudioPath ?? _originalAudioPath;
    if (path != null) await _player.play(DeviceFileSource(path));
  }

  Future<void> _stopAudio() async => await _player.stop();

  Future<void> _textToSpeech(String text) async => await _tts.speak(text);

  Future<void> _shareAudio() async {
    final path = _processedAudioPath ?? _originalAudioPath;
    if (path != null) await Share.shareXFiles([XFile(path)], text: 'Áudio editado com MultiEdit Pro!');
  }

  Future<void> _saveProject() async {
    final path = _processedAudioPath ?? _originalAudioPath;
    if (path == null) return;
    final nameController = TextEditingController(text: widget.project?.name ?? 'Projeto Voz');
    final confirm = await showDialog<bool>(context: context,
      builder: (context) => AlertDialog(title: const Text('Salvar Projeto'),
        content: TextField(controller: nameController, decoration: const InputDecoration(labelText: 'Nome')),
        actions: [TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Cancelar')),
          TextButton(onPressed: () => Navigator.pop(context, true), child: const Text('Salvar'))],
      ),
    );
    if (confirm == true) {
      final now = DateTime.now();
      final project = ProjectModel(
        name: nameController.text, type: 'voice', filePath: path,
        createdAt: widget.project?.createdAt ?? now, updatedAt: now,
      );
      widget.project == null
          ? await DatabaseService.instance.createProject(project)
          : await DatabaseService.instance.updateProject(project);
      if (mounted) ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('✅ Projeto salvo!')));
    }
  }

  @override
  void dispose() { _recorder.dispose(); _player.dispose(); _tts.stop(); super.dispose(); }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('🎙️ Modificador de Voz'),
        actions: [if (_originalAudioPath != null) IconButton(icon: const Icon(Icons.save), onPressed: _saveProject)],
      ),
      body: _isProcessing
          ? const Center(child: Column(mainAxisAlignment: MainAxisAlignment.center,
              children: [CircularProgressIndicator(), SizedBox(height: 15), Text('Processando áudio...')]))
          : Padding(padding: const EdgeInsets.all(20), child: SingleChildScrollView(child: Column(children: [
              ElevatedButton.icon(onPressed: _toggleRecording,
                icon: Icon(_isRecording ? Icons.stop : Icons.mic, size: 28),
                label: Text(_isRecording ? 'Parar Gravação' : 'Gravar Voz', style: const TextStyle(fontSize: 18)),
                style: ElevatedButton.styleFrom(backgroundColor: _isRecording ? Colors.red : Colors.green, minimumSize: const Size(double.infinity, 65)),
              ),
              const SizedBox(height: 15),
              OutlinedButton.icon(onPressed: _importAudio, icon: const Icon(Icons.video_file),
                label: const Text('Extrair Áudio de Vídeo', style: TextStyle(fontSize: 16)),
                style: OutlinedButton.styleFrom(minimumSize: const Size(double.infinity, 55)),
              ),
              const SizedBox(height: 25),
              const Text('🎭 Efeitos de Voz', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
              const SizedBox(height: 12),
              Wrap(spacing: 10, runSpacing: 8,
                children: _audioProcessor.voiceEffects.map((effect) => ChoiceChip(
                  label: Text(effect['name']), selected: _selectedEffect == effect['id'],
                  onSelected: (_) { _selectedEffect = effect['id']; _applySelectedEffect(); },
                  selectedColor: Colors.green, padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
                )).toList(),
              ),
              const SizedBox(height: 25),
              const Text('⚡ Velocidade', style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
              Slider(value: _speed, min: 0.5, max: 2.0, divisions: 15, label: '${_speed.toStringAsFixed(2)}x',
                onChanged: (v) => setState(() => _speed = v), onChangeEnd: (_) => _applySelectedEffect(),
              ),
              const SizedBox(height: 20),
              if (_originalAudioPath != null) Row(mainAxisAlignment: MainAxisAlignment.spaceEvenly, children: [
                ElevatedButton.icon(onPressed: _playAudio, icon: const Icon(Icons.play_arrow), label: const Text('Ouvir'),
                  style: ElevatedButton.styleFrom(backgroundColor: Colors.blue)),
                ElevatedButton.icon(onPressed: _stopAudio, icon: const Icon(Icons.stop), label: const Text('Parar'),
                  style: ElevatedButton.styleFrom(backgroundColor: Colors.redAccent)),
                ElevatedButton.icon(onPressed: _shareAudio, icon: const Icon(Icons.share), label: const Text('Compartilhar'),
                  style: ElevatedButton.styleFrom(backgroundColor: Colors.orange)),
              ]),
              const SizedBox(height: 30), const Divider(thickness: 2), const SizedBox(height: 20),
              const Text('📝 Texto em Fala', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
              const SizedBox(height: 12),
              TextField(decoration: const InputDecoration(labelText: 'Digite o texto', border: OutlineInputBorder()),
                maxLines: 3, textAlign: TextAlign.center, onSubmitted: _textToSpeech,
              ),
              const SizedBox(height: 12),
              ElevatedButton.icon(onPressed: () => _textToSpeech('Olá! Bem-vindo ao MultiEdit Pro!'),
                icon: const Icon(Icons.volume_up), label: const Text('🔊 Ouvir Texto', style: TextStyle(fontSize: 16)),
                style: ElevatedButton.styleFrom(minimumSize: const Size(double.infinity, 50)),
              ),
            ]))),
    );
  }
}
import 'package:flutter/material.dart';
import '../../models/project_model.dart';
import '../../services/database_service.dart';
import 'photo_editor.dart';
import 'video_editor.dart';
import 'voice_editor.dart';

class ProjectsScreen extends StatefulWidget {
  const ProjectsScreen({super.key});

  @override
  State<ProjectsScreen> createState() => _ProjectsScreenState();
}

class _ProjectsScreenState extends State<ProjectsScreen> with SingleTickerProviderStateMixin {
  late TabController _tabController;
  List<ProjectModel> _allProjects = [], _photoProjects = [], _videoProjects = [], _voiceProjects = [];
  bool _isLoading = true;

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 4, vsync: this);
    _loadProjects();
  }

  Future<void> _loadProjects() async {
    setState(() => _isLoading = true);
    try {
      final projects = await DatabaseService.instance.getAllProjects();
      setState(() {
        _allProjects = projects;
        _photoProjects = projects.where((p) => p.type == 'photo').toList();
        _videoProjects = projects.where((p) => p.type == 'video').toList();
        _voiceProjects = projects.where((p) => p.type == 'voice').toList();
      });
    } finally { setState(() => _isLoading = false); }
  }

  Future<void> _deleteProject(ProjectModel project) async {
    final confirm = await showDialog<bool>(context: context,
      builder: (context) => AlertDialog(title: const Text('Excluir Projeto'),
        content: const Text('Tem certeza? Esta ação não pode ser desfeita.'),
        actions: [TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Cancelar')),
          TextButton(onPressed: () => Navigator.pop(context, true), child: const Text('Excluir', style: TextStyle(color: Colors.red)))],
      ),
    );
    if (confirm == true) {
      await DatabaseService.instance.deleteProjectWithFiles(project);
      _loadProjects();
    }
  }

  void _openProject(ProjectModel project) {
    Widget screen;
    switch (project.type) {
      case 'photo': screen = PhotoEditor(project: project); break;
      case 'video': screen = VideoEditor(project: project); break;
      case 'voice': screen = VoiceEditor(project: project); break;
      default: return;
    }
    Navigator.push(context, MaterialPageRoute(builder: (_) => screen)).then((_) => _loadProjects());
  }

  Widget _buildProjectCard(ProjectModel project) {
    late IconData icon; late Color color;
    switch (project.type) {
      case 'photo': icon = Icons.photo; color = Colors.purple; break;
      case 'video': icon = Icons.videocam; color = Colors.redAccent; break;
      case 'voice': icon = Icons.mic; color = Colors.green; break;
      default: icon = Icons.file_copy; color = Colors.grey;
    }
    return Card(margin: const EdgeInsets.symmetric(horizontal: 15, vertical: 8), elevation: 3,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
      child: ListTile(
        leading: Container(padding: const EdgeInsets.all(10), decoration: BoxDecoration(
            color: color.withOpacity(0.15), borderRadius: BorderRadius.circular(8)),
            child: Icon(icon, color: color, size: 28)),
        title: Text(project.name, style: const TextStyle(fontWeight: FontWeight.w600)),
        subtitle: Text('Atualizado em ${project.updatedAt.day}/${project.updatedAt.month}/${project.updatedAt.year}',
            style: TextStyle(fontSize: 12, color: Colors.grey[600])),
        trailing: Row(mainAxisSize: MainAxisSize.min, children: [
          IconButton(icon: const Icon(Icons.edit, color: Colors.blue), onPressed: () => _openProject(project)),
          IconButton(icon: const Icon(Icons.delete, color: Colors.red), onPressed: () => _deleteProject(project)),
        ]),
        onTap: () => _openProject(project),
      ),
    );
  }

  Widget _buildEmptyState(String message, IconData icon) {
    return Center(child: Column(mainAxisAlignment: MainAxisAlignment.center, children: [
      Icon(icon, size: 70, color: Colors.grey[400]), const SizedBox(height: 20),
      Text(message, style: TextStyle(fontSize: 16, color: Colors.grey[600])),
    ]));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('💾 Meus Projetos'), centerTitle: true,
        actions: [IconButton(icon: const Icon(Icons.refresh), onPressed: _loadProjects)],
        bottom: TabBar(controller: _tabController, tabs: const [
          Tab(text: 'Todos', icon: Icon(Icons.folder)),
          Tab(text: 'Fotos', icon: Icon(Icons.photo)),
          Tab(text: 'Vídeos', icon: Icon(Icons.videocam)),
          Tab(text: 'Voz', icon: Icon(Icons.mic)),
        ]),
      ),
      body: _isLoading ? const Center(child: CircularProgressIndicator())
          : TabBarView(controller: _tabController, children: [
              _allProjects.isEmpty ? _buildEmptyState('Nenhum projeto salvo ainda', Icons.folder_open)
                  : ListView.builder(itemCount: _allProjects.length, itemBuilder: (_, i) => _buildProjectCard(_allProjects[i])),
              _photoProjects.isEmpty ? _buildEmptyState('Nenhum projeto de foto salvo', Icons.photo_library)
                  : ListView.builder(itemCount: _photoProjects.length, itemBuilder: (_, i) => _buildProjectCard(_photoProjects[i])),
              _videoProjects.isEmpty ? _buildEmptyState('Nenhum projeto de vídeo salvo', Icons.video_library)
                  : ListView.builder(itemCount: _videoProjects.length, itemBuilder: (_, i) => _buildProjectCard(_videoProjects[i])),
              _voiceProjects.isEmpty ? _buildEmptyState('Nenhum projeto de voz salvo', Icons.mic_none)
                  : ListView.builder(itemCount: _voiceProjects.length, itemBuilder: (_, i) => _buildProjectCard(_voiceProjects[i])),
            ]),
    );
  }

  @override
  void dispose() { _tabController.dispose(); super.dispose(); }
}

## 修改Gruntfile.js
fluxweb框架打包基于grunt工具，通过修改Gruntfile.js文件定义任务，注册任务，grunt命令执行任务。对Gruntfil.js文件说明如下：
### 任务定义
#### less预编译
```
less: {
	development: {
	    files: {
		"public/stylesheets/css/index.css": "public/stylesheets/less/index.less"
	    }
	}
}
```
files属性中定义了less编译成css后的输出路径，css输出路径为key,less路径为value,可采用key-value键的形式定义多组less编译输出
#### css压缩及合并
```
cssmin: {
	options: {
		shorthandCompacting: false,
		roundingPrecision: -1
	},
	target: {
		files: {
		   'dist/public/stylesheets/css/all.css': ['public/stylesheets/**/**.css']
		}
	}
}
```
files属性中定义了stylesheets目录下所有的css都压缩合并输出的打包目录下
#### javascript预编译
```
browserify: {
	options: {
		transform: [require('grunt-react').browserify]
	},
	app: {
		src: 'public/javascripts/app.js',
		dest: 'public/javascripts/bundle.js'
	}
}
```
#### javascript压缩
```
uglify: {
	options: {
		mangle: false//如果是js的压缩，此变量设置是否混淆函数和变量名称
	},
	my_target: {
		files: {
			'dist/public/javascripts/bundle.min.js': ['public/javascripts/bundle.js']
		}
	}
}
```
#### HTML替换
```
replace: {
	dist: {
		options: {
			patterns: [
			  {//替换引用压缩版本的脚本
			    match: new RegExp("<!--sourcejs begin-->([\\s\\S]*)<!--sourcejs end-->", "g"),
			    replacement: '<script type="text/javascript" src="javascripts/bundle.min.js"></script>'
			  },
			  {//替换引用压缩版本的样式
			    match: new RegExp("<!--sourcecss begin-->([\\s\\S]*)<!--sourcecss end-->", "g"),
			    replacement: '<link rel="stylesheet" type="text/css" href="stylesheets/css/all.css"/>'
			  }
			]
                },
		files: [
		    {expand: true, flatten: true, src: ['public/index.html'], dest: 'dist/public'}
		]
      }
}
```
#### 拷贝其他静态资源，如图片,第三方框架样式等
```
copy: {
	main: {
		files: [
		   {
			expand: true, src: ['public/javascripts/vendor/bootstrap/css/bootstrap.min.css'],
			dest: 'dist'
		   },
		   {
			expand: true, src: ['public/javascripts/vendor/bootstrap/fonts/**'],
			dest: 'dist'
		   },
		   {expand: true, src: ['public/images/**'], dest: 'dist'}]
	}
}
```
#### 清除打包目录
```
clean: {
	  build: {
	     src: ["dist"]
	  },
	  options: {
	     force: true
	  }
}
```
#### 文件监控
```
watch: {
	browserify:{
		files: [
			'public/javascripts/app.js',
			'public/javascripts/actions/**/*.js',
			'public/javascripts/components/**/*.js',
			'public/javascripts/stores/**/*.js'],
		tasks:  ['browserify'],
		options: {
			debounceDelay: 250,
		}
	}
}
```
### 任务程序加载与注册
```
grunt.loadNpmTasks('grunt-contrib-watch');// watch监听工具
grunt.loadNpmTasks('grunt-contrib-less');// less工具
grunt.loadNpmTasks('grunt-contrib-cssmin');// css压缩及合并工具
grunt.loadNpmTasks('grunt-contrib-concat');// js合并工具
grunt.loadNpmTasks('grunt-contrib-uglify');// js压缩工具
grunt.loadNpmTasks('grunt-contrib-clean');// 清除工具
grunt.loadNpmTasks('grunt-contrib-copy');// 拷贝工具
grunt.loadNpmTasks('grunt-replace');// 替换工具
grunt.loadNpmTasks('grunt-react');//react语法解析工具
grunt.loadNpmTasks('grunt-browserify');//require模块化工具
//编译并打包应用
grunt.registerTask("default", ['clean','less','cssmin','replace','browserify','uglify',"copy"]);
//仅编译js模块并监控文件变化
grunt.registerTask("monitor", ['browserify','watch']);
```
## 运行Grunt
```
grunt default//发布时运行
grunt monitor//开发时运行
```
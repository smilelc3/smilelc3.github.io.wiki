```powershell
# if error occurs, stop!
$ErrorActionPreference = "Stop"

# init env path
write-host -ForegroundColor green ("INFO  init Environment variable paths")
$root = Split-Path -Parent $MyInvocation.MyCommand.Definition

# Node.js https://nodejs.org/dist/v14.17.3/node-v14.17.3-win-x64.zip
$nodejsPath = Join-Path $root "\node-v14.17.3-win-x64"
$nodejsNpmPath = Join-Path $nodejsPath "\node_modules\npm\bin"

# git https://github.com/git-for-windows/git/releases/download/v2.32.0.windows.2/PortableGit-2.32.0.2-64-bit.7z.exe
$gitPath = Join-Path $root "\PortableGit\cmd"
$gitLinuxBinPath = Join-Path $root "\PortableGit\usr\bin"

# pandoc https://github.com/jgm/pandoc/releases/download/2.14.1/pandoc-2.14.1-windows-x86_64.zip
$pandocPath = Join-Path $root "\pandoc-2.14.1"


$blogFolder = "blog" 
$blogPath = Join-Path $root $blogFolder


$Env:Path = $nodejsPath + ";" `
    + $nodejsNpmPath + ";" `
    + $gitPath + ";" `
    + $gitLinuxBinPath + ";" `
    + $pandocPath + ";"


write-host -ForegroundColor green "---------------------------------------------"
write-host -ForegroundColor green ("INFO  root path: " + $root)
write-host -ForegroundColor green ("INFO  Node.js bin path: " + $nodejsPath)
write-host -ForegroundColor green ("INFO  NPM bin path: " + $nodejsNpmPath)
write-host -ForegroundColor green ("INFO  Pandoc bin path: " + $pandocPath)
write-host -ForegroundColor green ("INFO  Git bin path: " + $gitPath)
write-host -ForegroundColor green ("INFO  Git Linux bin path: " + $gitLinuxBinPath)
write-host 
write-host -ForegroundColor green ("INFO  Git user name: " + (git config user.name))
write-host -ForegroundColor green ("INFO  Git user email: " + (git config user.email))
write-host 
write-host -ForegroundColor green ("INFO  blog path: " + $blogPath)
write-host -ForegroundColor green "---------------------------------------------"



# cd root
Set-Location $root


function Init () {
    $tabaoDist = "https://registry.npm.taobao.org"
    $huaweiInDist = "http://npm.inhuawei.com"
    $Dist = $tabaoDist
    npm config set registry $Dist --global
    
    npm uninstall --global hexo
    npm install hexo-cli --global
    
    if ((Test-Path $blogPath) -eq "True") {
        write-host -ForegroundColor yellow "WARN   blog folder exist, will remove it"
        Remove-Item $blogPath -Recurse -Force
    }
    hexo init $blogFolder
    Set-Location $blogFolder
    npm install
    
    # install plugins
    npm install hexo-deployer-git --save
    npm install hexo-theme-next@latest
    npm uninstall hexo-renderer-marked
    npm install hexo-renderer-pandoc
    npm install hexo-word-counter
    npm install hexo-generator-searchdb
    
    
    hexo clean
    hexo generate
    # hexo server --debug
    
    Set-Location $root 
}

function Deploy () {
    # cd root
    Set-Location $blogPath

    # move all posts to hexo
    $srcPostPath = Join-Path $root "posts_backup"
    $destPostPath = Join-Path $blogPath "\source\_posts"
    Remove-Item -Path ($destPostPath + "\*") -Recurse -Force
    Copy-Item -Path ($srcPostPath + "\*") -Destination $destPostPath

    # ssh key
    # ssh-keygen.exe -t rsa -C "smile@liuchang.men" -f C:\Users\l30014168\Desktop\blogProject\id_rsa
    # https://blog.csdn.net/SCHOLAR_II/article/details/72191042



    # start deploy blog
    hexo clean
    hexo deploy --generate

    Set-Location $root
}


$type =  Read-Host "input Number(default[2]): init blog project[1] | deploy[2]"

if ($type -eq "1") {
    Init
} elseif ($type -eq "2") {
    Deploy
} else {
    Deploy
}
```
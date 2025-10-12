# My First Go Automation Script — URL Health Checker

This project is my first Go (Golang) program. It is a simple automation tool that checks whether websites are up or down by sending HTTP requests and reporting their status.

## What It Does

- Takes a list of URLs (hardcoded in the script)  
- Sends an HTTP GET request to each URL  
- Reports if the site is up (status code 200) or down (error or other status)  
- Displays clear messages for quick understanding

## Why I Built This

As someone new to Go, I wanted a small but practical project to get comfortable with:

- Go syntax and structure  
- Working with packages and imports  
- Making basic HTTP requests  
- Writing and using functions and loops  
- Handling errors gracefully

This script helped me understand how to build simple, functional automation in Go.

## How to Run It

1. Install Go from [https://go.dev/dl](https://go.dev/dl)  
2. Save the script as `url_check.go`  
3. Run the script using:

```bash
go run url_check.go
```
## Example Output

https://google.com is UP
https://thissitedoesnotexist.com is DOWN: dial tcp ...

## What I Learned

- Declaring slices and iterating over them  
- Using the `net/http` package to make requests  
- Handling timeouts with `http.Client`  
- Using `fmt.Printf` for formatted output  
- Managing errors without crashing the program

## Next Steps

- Read URLs from a file instead of hardcoding  
- Save results to CSV or JSON  
- Add concurrency to speed up checks  
- Build a CLI interface with flags and help messages

## About Me

I’m Alvaro, a Computer Systems Engineering student at the University of Bath, exploring Go for automation and systems programming.

> This is my first step into Go — simple, effective, and a foundation for bigger projects to come.

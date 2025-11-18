# ESXi MCP Server

A Model Control Protocol (MCP) server for VMware ESXi management that provides real-time monitoring and information retrieval capabilities for standalone ESXi hosts.

## Features

- **Host Information**: CPU, memory, and storage statistics with live usage metrics
- **Virtual Machine Management**: Detailed VM information including resource usage
- **Datastore Management**: Browse and list ISO/VMDK images across all datastores
- **Real-time Monitoring**: Live CPU and memory usage percentages
- **Dual Mode Operation**: Can run as both an MCP server and a standalone CLI tool

## Installation

### Prerequisites

- Python 3.7+
- VMware vSphere API Python bindings
- FastMCP library

### Install Dependencies

```bash
pip install pyvmomi fastmcp
```

## Usage

### As MCP Server

Run the server to expose ESXi management tools via MCP:

```bash
python exsi-mcp-server.py
```

### As CLI Tool

Use directly from command line to query ESXi information:

```bash
# Get overall ESXi host information
python exsi-mcp-server.py --host 192.168.1.100 --user root --password yourpassword

# Get specific VM information
python exsi-mcp-server.py --host 192.168.1.100 --user root --password yourpassword --vm "VM-Name"
```

## MCP Tools Available

When running as an MCP server, the following tools are exposed:

### 1. `get_esxi_info`
Retrieves comprehensive information about the ESXi host including:
- CPU cores, threads, speed, and usage percentage
- Memory size and usage percentage
- Datastore capacity, free space, and usage
- VM count and basic VM information

**Parameters:**
- `host`: ESXi host IP address or FQDN
- `user`: ESXi username (typically 'root')
- `password`: ESXi password

### 2. `get_vm_info`
Fetches detailed information about a specific virtual machine.

**Parameters:**
- `host`: ESXi host IP address or FQDN
- `user`: ESXi username
- `password`: ESXi password
- `vm_name`: Name of the virtual machine

### 3. `get_datastore_images`
Lists all ISO and VMDK files across all datastores on the ESXi host.

**Parameters:**
- `host`: ESXi host IP address or FQDN
- `user`: ESXi username
- `password`: ESXi password

## Example Output

### Host Information
```json
{
  "host": "192.168.1.100",
  "cpu": {
    "cores": 8,
    "threads": 16,
    "speed_GHz": 3.2,
    "usage_pct": 25.4,
    "usage_MHz": 2032
  },
  "memory": {
    "total_GB": 64.0,
    "usage_MB": 16384,
    "usage_pct": 25.0
  },
  "storage": [
    {
      "name": "datastore1",
      "capacity_GB": 500.0,
      "free_GB": 350.2,
      "used_pct": 29.96
    }
  ],
  "vm_count": 3,
  "vms": [...]
}
```

### VM Information
```json
{
  "name": "Ubuntu-Server",
  "cpu": 2,
  "memory_MB": 4096,
  "power_state": "poweredOn",
  "guest_OS": "Ubuntu Linux (64-bit)",
  "cpu_usage_MHz": 150,
  "memory_usage_MB": 2048
}
```

## Security Considerations

- This tool uses unverified SSL contexts for ESXi connections
- Store credentials securely and avoid hardcoding passwords
- Consider using environment variables or secure credential storage
- Ensure network connectivity is secured between the MCP server and ESXi host

## Configuration

### ESXi Host Requirements

- ESXi 6.0 or later
- SSH/API access enabled
- Valid user account with appropriate privileges

### Network Requirements

- Network connectivity to ESXi host on port 443 (HTTPS)
- Firewall rules allowing outbound connections from MCP server

## Error Handling

The server includes comprehensive error handling for:
- Connection failures to ESXi hosts
- Authentication errors
- Missing virtual machines
- Datastore access issues

## Development

### Project Structure
```
├── exsi-mcp-server.py    # Main server implementation
└── README.md            # This file
```

### Key Functions
- `connect_esxi()`: Establishes connection to ESXi host
- `get_host_object()`: Retrieves ESXi host system object
- `fetch_esxi_info()`: Collects comprehensive host information
- `fetch_vm_info()`: Retrieves specific VM details
- `fetch_datastore_images()`: Lists datastore contents

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve this ESXi MCP server.

## License

This project is open source. Please ensure compliance with VMware's API usage terms and conditions.

## Troubleshooting

### Common Issues

1. **Connection Refused**: Ensure ESXi host has API access enabled
2. **Authentication Failed**: Verify username and password
3. **SSL Errors**: The server uses unverified SSL context by design for lab environments
4. **VM Not Found**: Check VM name spelling and case sensitivity

### Debug Tips

- Test connectivity using vSphere Client first
- Verify ESXi host accessibility via ping
- Check ESXi logs for authentication attempts
- Ensure Python dependencies are correctly installed
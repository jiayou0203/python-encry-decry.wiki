Welcome to the python-encry-decry wiki!


from Crypto.PublicKey import RSA
from Crypto.Signature import PKCS1_v1_5
from Crypto.Hash import MD5, SHA1, SHA256
import base64
import warnings
warnings.filterwarnings("ignore")
import time
import urllib.parse
import requests
import logging,json


def encrpt(data, privateKey):
    private_keyBytes = base64.b64decode(privateKey)
    priKey = RSA.importKey(private_keyBytes)
    # priKey = RSA.importKey(privateKey)
    signer = PKCS1_v1_5.new(priKey, )
    # SIGNATURE_ALGORITHM = "MD5withRSA"
    hash_obj = MD5.new(data.encode('utf-8'))
    # SIGNATURE_ALGORITHM = "SHA1withRSA"
    # hash_obj = SHA1.new(data.encode('utf-8'))
    # SIGNATURE_ALGORITHM = "SHA256withRSA"
    # hash_obj = SHA256.new(data.encode('utf-8'))
    signature = base64.b64encode(signer.sign(hash_obj))
    return signature



def hook_qingqiu(ppDeviceId,PP_DEVICE_TYPE,PP_CLIENT_VER,Pp_timestamp,pptoken,Pp_req_sign,Pp_req_sign_2):
    url = ""
    payload = ""   #post请求包体内容
    headers = {
        'Host': '',
        'Pp_device_id':ppDeviceId,
        'Pp_device_type':PP_DEVICE_TYPE,
        'Pp_client_ver': PP_CLIENT_VER,
        'Pp_timestamp': Pp_timestamp,
        'Pp_phone_lock': '-1',
        'User-Agent': '',
        'Pp_channel': 'googleplay',
        'Pp_token': pptoken,
        'Pp_req_sign':Pp_req_sign,
        'Pp_req_sign_2': Pp_req_sign_2,
        'Accept-Encoding': 'gzip, deflate',
        'Content-Type': 'application/json; charset=UTF-8',
        'Content-Length': '65'
    }

    response = requests.request("POST", url, headers=headers, data=payload)

    print(response.text)

'''
    try:
        ret = requests.post(url=url, headers=headers, data=json.dumps(payload))
        # ret = requests.post(url=myUrl, headers=headers, json=data,timeout = cfg.timeout )
        response_data = ret.json()
    except Exception as e:
        logging.info('getCapacityData [Error]: ' + str(e))
        '''



if __name__ == '__main__':
    privateKey = '''私钥在这补充'''

     #Pp_device_id字段生成
    deviceInfo = "";    #终端设备前缀
    ppDeviceId = deviceInfo + "";    #终端设备完整字段
    print("Pp_device_id字段：%s"%ppDeviceId)
    # Pp_device_type字段生成
    PP_DEVICE_TYPE = "ANDROID"
    print("Pp_device_type字段：%s" % PP_DEVICE_TYPE)
    # Pp_client_ver字段生成
    PP_CLIENT_CODE = "";
    PP_CLIENT_VER = PP_CLIENT_CODE + "";
    print("Pp_client_ver字段：%s" % PP_CLIENT_VER)
    # Pp_timestamp字段生成
    ppTimestamp = current_milli_time = lambda: int(round(time.time() * 1000));   #时间戳字段
    Timestamp=str(ppTimestamp())
    print("Pp_timestamp字段：%s" % ppTimestamp())
    #Pp_token字段生成，需要手动填写
    pptoken=""  #需要token的请求
    print("Pp_token字段：%s" % pptoken)


    Pp_req_sign=ppDeviceId+PP_DEVICE_TYPE + PP_CLIENT_VER + str(ppTimestamp())+str(pptoken)
    print(Pp_req_sign)
    Pp_req_sign_encry = encrpt(Pp_req_sign, privateKey)
    signature=Pp_req_sign_encry.decode('utf-8')
    signature=urllib.parse.quote(signature)
    print(signature)
 #   body_accountNo=input("accountNo:")
 #   print(body_accountNo)
 #   body = "{\"accountNo\":\""+body_accountNo+"\",\"businessType\":2}"
    body=""
    print(body)
    Pp_req_sign_2_encry = encrpt(body, privateKey)
    Pp_req_sign_2_signature = Pp_req_sign_2_encry.decode('utf-8')
    Pp_req_sign_2_signature=urllib.parse.quote(Pp_req_sign_2_signature)
    print(Pp_req_sign_2_signature)
    # hook_qingqiu(ppDeviceId,PP_DEVICE_TYPE,PP_CLIENT_VER,Timestamp,pptoken,signature,Pp_req_sign_2_signature)


# reimagined-robotimport streamlit as st
import streamlit.components.v1 as components
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain.agents import initialize_agent, AgentType
from langchain.memory import ConversationBufferMemory
from langchain_core.tools import Tool
from langchain.callbacks.base import BaseCallbackHandler
from langchain_community.tools import DuckDuckGoSearchRun
import math
import os
import sqlite3
import PyPDF2

# --- ตั้งค่าหน้าจอ ---
st.set_page_config(page_title="DaruMA AI Agent", page_icon="🤖", layout="wide")

# --- Initialize Database ---
def init_mock_db():
    conn = sqlite3.connect('company.db')
    cursor = conn.cursor()
    cursor.execute('CREATE TABLE IF NOT EXISTS employees (id INTEGER PRIMARY KEY, name TEXT, department TEXT, salary INTEGER)')
    cursor.execute("SELECT COUNT(*) FROM employees")
    if cursor.fetchone()[0] == 0:
        cursor.executemany('INSERT INTO employees (name, department, salary) VALUES (?, ?, ?)', 
                           [('สมชาย', 'IT', 55000), ('สมศรี', 'HR', 45000), ('อนันต์', 'IT', 70000)])
        conn.commit()
    conn.close()
init_mock_db()

# --- ระบบคลังเครื่องมือ (Tools) ---
# 1. คำนวณ
math_tool = Tool(name="Calculator", func=lambda x: str(eval(x)), description="ใช้คำนวณเลข")
# 2. ค้นหา
search_tool = Tool(name="Web_Search", func=DuckDuckGoSearchRun().run, description="ใช้ค้นหาข้อมูล")
# 3. ฐานข้อมูล
def query_db(q):
    conn = sqlite3.connect('company.db')
    res = conn.execute(q).fetchall()
    conn.close()
    return str(res)
db_tool = Tool(name="Database_Query", func=query_db, description="ใช้สืบค้นข้อมูลพนักงาน")
# 4. สร้างเว็บ
def build_web(html):
    st.session_state.html_code = html
    return "สร้างหน้าเว็บสำเร็จแล้ว!"
web_tool = Tool(name="Web_Builder", func=build_web, description="ใช้สร้างหน้าเว็บไซต์")
# 5. เจนภาพ/วิดีโอ (Mock)
img_tool = Tool(name="Image_Gen", func=lambda x: "🖼️ สร้างภาพสำเร็จ: [Link_Image]", description="วาดรูป")
vid_tool = Tool(name="Video_Gen", func=lambda x: "🎥 สร้างวิดีโอสำเร็จ: [Link_Video]", description="สร้างวิดีโอ")

tools = [math_tool, search_tool, db_tool, web_tool, img_tool, vid_tool]

# --- UI หลัก ---
st.title("🤖 DaruMA AI - All-in-One Agent")

api_key = st.sidebar.text_input("ใส่ Google Gemini API Key:", type="password")

if api_key:
    llm = ChatGoogleGenerativeAI(model="gemini-1.5-pro", google_api_key=api_key)
    memory = ConversationBufferMemory(memory_key="chat_history", return_messages=True)
    agent = initialize_agent(tools, llm, agent=AgentType.CHAT_CONVERSATIONAL_REACT_DESCRIPTION, memory=memory)

    col1, col2 = st.columns([1, 1])

    with col1:
        st.subheader("แชทกับ AI")
        if "messages" not in st.session_state: st.session_state.messages = []
        for msg in st.session_state.messages:
            st.chat_message(msg["role"]).write(msg["content"])
        
        if prompt := st.chat_input():
            st.chat_message("user").write(prompt)
            st.session_state.messages.append({"role": "user", "content": prompt})
            response = agent.run(prompt)
            st.chat_message("assistant").write(response)
            st.session_state.messages.append({"role": "assistant", "content": response})

    with col2:
        st.subheader("Live Workspace")
        if "html_code" in st.session_state:
            components.html(st.session_state.html_code, height=400)
        else:
            st.info("สั่ง AI ให้สร้างเว็บไซต์ แล้วผลลัพธ์จะขึ้นที่นี่")
else:
    st.warning("กรุณาใส่ API Key ที่แถบด้านซ้าย")
streamlit
langchain
langchain-google-genai
langchain-community
duckduckgo-search
PyPDF2
pandas
